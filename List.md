<div class="markdown-body">
                <div class="markdown-heading"><h1 class="heading-element">📙 List</h1><a id="user-content--member" class="anchor" aria-label="Permalink: 📙 Member" href="#-member"></a></div>
<div class="markdown-heading"><h3 class="heading-element">📄 목록</h3><a id="user-content-️-목록" class="anchor" aria-label="Permalink:목록" href="#️-회원-가입"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<ul>
<li>관리자로 로그인할 경우 헤더에 '상품 등록' 버튼을 보이게 하여, 클릭 시 이동할 수 있습니다. 또, 권한이 없다면 등록할 수 없습니다.</li>
<li>신상품 순, 페이지당 상품이 n개씩 노출되도록 구현하였습니다. (구현중)</li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">💻 code</h3><a id="user-content--code" class="anchor" aria-label="Permalink: 💻 code" href="#-code"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>

<!-- 매퍼 -->
<details>
<summary>GoodsMapper.xml</summary>
<div markdown="1">

```java

<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="org.zerock.mapper.GoodsMapper">

	테이블의 모든 값 읽기
	<select id="getList" resultType="org.zerock.domain.GoodsVO">
		<![CDATA[
		select * from Shop_goods where gno > 0
		]]>
	</select>

	<insert id="insert">
		insert into Shop_goods (gno, gname, price, quantity) values
		(#{gno}, #{gname}, #{price}, #{quantity})
	</insert>

	<insert id="insertWithOption">
	 INSERT INTO Shop_goods (gno, gname, price, quantity, information, title_img, info_img) VALUES 
    (#{gno}, #{gname}, #{price}, #{quantity}, #{information, jdbcType=VARCHAR}, #{title_img, jdbcType=VARCHAR}, #{info_img, jdbcType=VARCHAR})
	</insert>

	gno에 해당하는 값 읽기
	<select id="read" resultType="org.zerock.domain.GoodsVO">
		select * from Shop_goods where gno = #{gno}
	</select>
	
	<delete id="delete">
	delete from Shop_goods where gno = #{gno}
	</delete>
	
	<update id="update">
	update Shop_goods set gname = #{gname}, price = #{price}, quantity = #{quantity}, information = #{information, jdbcType=VARCHAR},
						  title_img  = #{title_img, jdbcType=VARCHAR}, info_img = #{info_img, jdbcType=VARCHAR}, update_date = sysdate
						  where gno = #{gno}
	</update>

</mapper>

```

</div>
</details>

<!-- 서비스 -->
<details>
<summary>GoodsServiceImpl.java</summary>
<div markdown="1">

```java

package org.zerock.service;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.zerock.domain.Criteria;
import org.zerock.domain.GoodsAttachVO;
import org.zerock.domain.GoodsVO;
import org.zerock.mapper.GoodsAttachMapper;
import org.zerock.mapper.GoodsMapper;

import lombok.AllArgsConstructor;
import lombok.Setter;
import lombok.extern.log4j.Log4j2;

@Log4j2
@Service
@AllArgsConstructor //모든 파라미터를 이용하는 생성자
public class GoodsServiceImpl implements GoodsService {
	
	//mapper의 context 자동 주입
	@Setter(onMethod_ = @Autowired)
	private GoodsMapper mapper;
	
	@Setter(onMethod_ = @Autowired)
	private GoodsAttachMapper attachMapper;
	
	@Override
	public GoodsVO get(String gno) { //gno에 해당하는 모든 값 출력 
		log.info("get......" + gno);
		
		return mapper.read(gno);
	}
	
	@Override
	public List<GoodsVO> getList() {
		log.info("getList......");
		
		return mapper.getList();
	}
	
	@Override
	public List<GoodsVO> getList(Criteria cri) {
		log.info("getList with Criteria" + cri);
		
		return mapper.getListWithPaging(cri);
	}
	
	@Override
	public List<GoodsAttachVO> getAttachList(String gno) { 
		log.info("get Attach List by gno " + gno);
		
		return attachMapper.findByGno(gno);
	}

	@Transactional
	@Override
	public void register(GoodsVO goods) {
	    log.info("register......" + goods);
	    
	    mapper.insert(goods);
	    
	    // attachList가 null이거나 비어있는 경우 처리
	    if (goods.getAttachList() == null || goods.getAttachList().isEmpty()) {
	        return;
	    }
	    
	    // attachList에 있는 각 attach에 gno 설정 후 삽입
	    for (GoodsAttachVO attach : goods.getAttachList()) {
	        if (attach != null) {
	            attach.setGno(goods.getGno());
	            attachMapper.insert(attach);
	        }
	    }
	}


	@Override
	public boolean modify(GoodsVO goods) {
		
		log.info("modify......" + goods);
		return mapper.update(goods) == 1;
	}

	@Override
	public boolean remove(String gno) {
		log.info("remove......" + gno);
		
		return mapper.delete(gno) == 1; //delete() == 1(성공)이면 T
	}

	@Override
	public boolean remove(long gno) {
		// TODO Auto-generated method stub
		return false;
	}
}

```

</div>
</details>

<!-- 컨트롤러 -->
<details>
<summary>GoodsController.java</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details>

<div class="markdown-heading"><h3 class="heading-element">📷 View</h3><a id="user-content--view" class="anchor" aria-label="Permalink: 📷 View" href="#-view"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>

<details>
<summary>반응형 그리드 레이아웃 (구현중)</summary>
<p><img src="https://github.com/kimjeong-eun/shopProject/assets/159993625/793d795d-e8de-448b-bdaf-095b8bf54fa4"/></p>
</details>

<details>
<summary>신상품 순, 페이지당 상품이 12개씩 노출되도록 구현</summary>
<p><img src="https://github.com/kimjeong-eun/shopProject/assets/159993625/fd54ce13-0cd6-40b5-9f98-5ff40d5f84a7"/></p>
</details>

<details>
<summary>관리자 아이디로 로그인한 경우, '상품 등록' 버튼 노출</summary>
<p><img src="https://github.com/kimjeong-eun/shopProject/assets/159993625/105c3f84-6dea-4b1c-8380-48a809838b51"/></p>
</details>

<details>
<summary>상품명 클릭 시 새 탭으로 상세 보기</summary>
<p><img src="https://github.com/kimjeong-eun/shopProject/assets/159993625/5e664e39-011c-4288-bb73-e870631ae785"/></p>
</details>



<div class="markdown-body">
<div class="markdown-heading"><h1 class="heading-element">⚒ Admin</h1><a id="user-content--member" class="anchor" aria-label="Permalink: ⚒ Admin" href="#-member"></a></div>

<div class="markdown-heading"><h3 class="heading-element">✏ 등록 </h3><a id="user-content-️-mypage회원-정보-수정" class="anchor" aria-label="Permalink: ✏ 관리자" href="#️-mypage회원-정보-수정"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<ul>
<li>상품 번호, 상품명, 판매가, 상품 설명, 상품 이미지를 입력하여 상품 등록</li>
<li>고객의 편의성을 위해 ‘초기화’ 버튼을 눌러 작성할 수 있도록 하였습니다.</li>
<li>바이러스 등의 공격을 차단하기 위한 확장자 제한 기능<li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">💻 code</h3><a id="user-content--code-1" class="anchor" aria-label="Permalink: 💻 code" href="#-code-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>


<div class="markdown-heading"><h3 class="heading-element">📷 View</h3><a id="user-content—view-1" class="anchor" aria-label="Permalink: 📷 View" href="#-view-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path ᴰ="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<details>
<summary> Image </summary>
<p>이미지</p>
</details>

<div class="markdown-heading"><h3 class="heading-element">✂ 수정 </h3><a id="user-content-️-mypage회원-정보-수정" class="anchor" aria-label="Permalink: ✏ 관리자" href="#️-mypage회원-정보-수정"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<ul>
<li>관리자 로그인 시 클릭하면 수정 페이지로 이동할 수 있는 ‘수정’ 버튼이 등장합니다. 요기두 업로드 서술~<li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">💻 code</h3><a id="user-content--code-1" class="anchor" aria-label="Permalink: 💻 code" href="#-code-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>


<div class="markdown-heading"><h3 class="heading-element">📷 View</h3><a id="user-content—view-1" class="anchor" aria-label="Permalink: 📷 View" href="#-view-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path ᴰ="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<details>
<summary> Image </summary>
<p>이미지</p>
</details>

<div class="markdown-heading"><h3 class="heading-element">🗑 삭제 </h3><a id="user-content-️-mypage회원-정보-수정" class="anchor" aria-label="Permalink: ✏ 관리자" href="#️-mypage회원-정보-수정"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<ul>
<li>- 상품 삭제 > 상품 목록으로 이동, 모달 창으로 확인<li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">💻 code</h3><a id="user-content--code-1" class="anchor" aria-label="Permalink: 💻 code" href="#-code-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>


<div class="markdown-heading"><h3 class="heading-element">📷 View</h3><a id="user-content—view-1" class="anchor" aria-label="Permalink: 📷 View" href="#-view-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path ᴰ="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<details>
<summary> Image </summary>
<p>이미지</p>
</details>