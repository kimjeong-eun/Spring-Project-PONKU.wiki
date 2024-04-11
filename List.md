<div class="markdown-body">
                <div class="markdown-heading"><h1 class="heading-element">📌 Member</h1><a id="user-content--member" class="anchor" aria-label="Permalink: 📌 Member" href="#-member"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<div class="markdown-heading"><h3 class="heading-element">✔️ 회원 가입</h3><a id="user-content-️-회원-가입" class="anchor" aria-label="Permalink: ✔️ 회원 가입" href="#️-회원-가입"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<ul>
<li>ID를 PK로 설정하여 중복 가입을 막기 위해 Ajax를 사용하여 사용자가 ID를 입력 시 이미 가입된 아이디인지 아닌지<br>
입력하는 동시에 Text를 뿌려줌</li>
<li>주소 API를 연동하여 사용자의 주소를 입력할 수 있게 해줌</li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">💻 code</h3><a id="user-content--code" class="anchor" aria-label="Permalink: 💻 code" href="#-code"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<details>
<summary> MemberController.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//로그인 - 회원 가입 컨트롤러</span>
<span class="pl-c1">@</span><span class="pl-c1">RestController</span>(<span class="pl-s">"memberController"</span>)
<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s">"/movie"</span>)
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberController</span> {
		
	<span class="pl-c">//얘를 호출하면 MemberServiceImpl이 딸려 들어옴</span>
	<span class="pl-c1">@</span><span class="pl-c1">Resource</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberService</span> <span class="pl-s1">memberService</span>;
	
	<span class="pl-c">//회원 가입 화면</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/join"</span>, <span class="pl-s1">method</span> = <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>)
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">join</span>() <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/join"</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}
	
	<span class="pl-c">//주소 API 연결</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/jusoPopup"</span>)
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">juso</span>() <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
			
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/jusoPopup"</span>);
			
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}

	<span class="pl-c">//회원 가입 처리</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/join_ok"</span>, <span class="pl-s1">method</span> = <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>)
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">join_ok</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span>{

		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		<span class="pl-s1">memberService</span>.<span class="pl-en">memberJoin</span>(<span class="pl-s1">dto</span>);
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/login"</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}
	
	<span class="pl-c">//ID 중복 확인</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/idcheck"</span>,<span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>,<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>})
	<span class="pl-c1">@</span><span class="pl-c1">ResponseBody</span>
        <span class="pl-k">public</span> <span class="pl-smi">Map</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt; <span class="pl-en">idcheck</span>(<span class="pl-c1">@</span><span class="pl-c1">RequestBody</span> <span class="pl-smi">String</span> <span class="pl-s1">id</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
		<span class="pl-smi">int</span> <span class="pl-s1">count</span>=<span class="pl-c1">0</span>;
		<span class="pl-smi">Map</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt; <span class="pl-s1">map</span> = <span class="pl-k">new</span> <span class="pl-smi">HashMap</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt;();
		<span class="pl-s1">count</span> = <span class="pl-s1">memberService</span>.<span class="pl-en">idcheck</span>(<span class="pl-s1">id</span>);
		<span class="pl-s1">map</span>.<span class="pl-en">put</span>(<span class="pl-s">"cnt"</span>, <span class="pl-s1">count</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">map</span>;
	}
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//로그인 - 회원 가입 컨트롤러
@RestController(&quot;memberController&quot;)
@RequestMapping(&quot;/movie&quot;)
public class MemberController {
		
	//얘를 호출하면 MemberServiceImpl이 딸려 들어옴
	@Resource
	private MemberService memberService;
	
	//회원 가입 화면
	@RequestMapping(value = &quot;/join&quot;, method = RequestMethod.GET)
	public ModelAndView join() throws Exception {
		
		ModelAndView mav = new ModelAndView();
		mav.setViewName(&quot;member/join&quot;);
		
		return mav;
	}
	
	//주소 API 연결
	@RequestMapping(value = &quot;/jusoPopup&quot;)
	public ModelAndView juso() throws Exception {
			
		ModelAndView mav = new ModelAndView();
		mav.setViewName(&quot;member/jusoPopup&quot;);
			
		return mav;
	}

	//회원 가입 처리
	@RequestMapping(value = &quot;/join_ok&quot;, method = RequestMethod.POST)
	public ModelAndView join_ok(MemberDTO dto) throws Exception{

		ModelAndView mav = new ModelAndView();
		memberService.memberJoin(dto);
		mav.setViewName(&quot;member/login&quot;);
		
		return mav;
	}
	
	//ID 중복 확인
	@RequestMapping(value = &quot;/idcheck&quot;,method = {RequestMethod.GET,RequestMethod.POST})
	@ResponseBody
        public Map<Object, Object> idcheck(@RequestBody String id) throws Exception {
		
		int count=0;
		Map<Object, Object> map = new HashMap<Object, Object>();
		count = memberService.idcheck(id);
		map.put(&quot;cnt&quot;, count);
		
		return map;
	}
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> MemberServiceImpl.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//MemberService 인터페이스를 구현한 Class</span>
<span class="pl-c1">@</span><span class="pl-c1">Service</span>(<span class="pl-s">"memberService"</span>) <span class="pl-c">//객체 생성</span>
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberServiceImpl</span> <span class="pl-k">implements</span> <span class="pl-smi">MemberService</span> {
	
	<span class="pl-c1">@</span><span class="pl-c1">Autowired</span> <span class="pl-c">////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberMapper</span> <span class="pl-s1">memberMapper</span>; <span class="pl-c">//의존성 주입</span>
		
	<span class="pl-c">//ID 중복 확인</span>
	<span class="pl-c1">@</span><span class="pl-c1">Override</span>
	<span class="pl-k">public</span> <span class="pl-smi">int</span> <span class="pl-en">idcheck</span>(<span class="pl-smi">String</span> <span class="pl-s1">id</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		<span class="pl-smi">int</span> <span class="pl-s1">count</span> = <span class="pl-s1">memberMapper</span>.<span class="pl-en">idcheck</span>(<span class="pl-s1">id</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">count</span>;
	}

	<span class="pl-c">//회원 가입 처리</span>
	<span class="pl-c1">@</span><span class="pl-c1">Override</span> 
	<span class="pl-k">public</span> <span class="pl-smi">void</span> <span class="pl-en">memberJoin</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		<span class="pl-s1">memberMapper</span>.<span class="pl-en">memberjoin</span>(<span class="pl-s1">dto</span>);
	}
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//MemberService 인터페이스를 구현한 Class
@Service(&quot;memberService&quot;) //객체 생성
public class MemberServiceImpl implements MemberService {
	
	@Autowired ////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.
	private MemberMapper memberMapper; //의존성 주입
		
	//ID 중복 확인
	@Override
	public int idcheck(String id) throws Exception {
		int count = memberMapper.idcheck(id);
		
		return count;
	}

	//회원 가입 처리
	@Override 
	public void memberJoin(MemberDTO dto) throws Exception {
		memberMapper.memberjoin(dto);
	}
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> memberMapper.xml </summary>
<div class="highlight highlight-text-xml notranslate position-relative overflow-auto"><pre>&lt;?<span class="pl-ent">xml</span><span class="pl-e"> version</span>=<span class="pl-s"><span class="pl-pds">"</span>1.0<span class="pl-pds">"</span></span><span class="pl-e"> encoding</span>=<span class="pl-s"><span class="pl-pds">"</span>UTF-8<span class="pl-pds">"</span></span>?&gt;
&lt;!<span class="pl-ent">DOCTYPE</span> <span class="pl-e">mapper</span>
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd"&gt;

&lt;<span class="pl-ent">mapper</span> <span class="pl-e">namespace</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.mapper.MemberMapper<span class="pl-pds">"</span></span>&gt;

<span class="pl-c"><span class="pl-c">&lt;!--</span> 회원 가입 <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">insert</span> <span class="pl-e">id</span>=<span class="pl-s"><span class="pl-pds">"</span>memberjoin<span class="pl-pds">"</span></span> <span class="pl-e">parameterType</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.dto.MemberDTO<span class="pl-pds">"</span></span>&gt;
	insert into moviemember (id,name,pwd,email1,email2,roadFullAddr,birth_year,birth_month,birth_day) values
	(#{id},#{name},#{pwd},#{email1},#{email2},#{roadFullAddr},#{birth_year},#{birth_month},#{birth_day})
&lt;/<span class="pl-ent">insert</span>&gt;
&lt;/<span class="pl-ent">mapper</span>&gt;</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="<?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?>
<!DOCTYPE mapper
PUBLIC &quot;-//mybatis.org//DTD Mapper 3.0//EN&quot;
&quot;http://mybatis.org/dtd/mybatis-3-mapper.dtd&quot;>

<mapper namespace=&quot;com.finalProject.mapper.MemberMapper&quot;>

<!-- 회원 가입 -->
<insert id=&quot;memberjoin&quot; parameterType=&quot;com.finalProject.dto.MemberDTO&quot;>
	insert into moviemember (id,name,pwd,email1,email2,roadFullAddr,birth_year,birth_month,birth_day) values
	(#{id},#{name},#{pwd},#{email1},#{email2},#{roadFullAddr},#{birth_year},#{birth_month},#{birth_day})
</insert>
</mapper>" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<div class="markdown-heading"><h3 class="heading-element">📷 View</h3><a id="user-content--view" class="anchor" aria-label="Permalink: 📷 View" href="#-view"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<details>
<summary> Image </summary>
<p><img src="https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/raw/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/%ED%9A%8C%EC%9B%90%20%EA%B0%80%EC%9E%85.png" alt="회원 가입 화면"></p>
</details>
<hr>
<div class="markdown-heading"><h3 class="heading-element">✔️ MyPage(회원 정보 수정)</h3><a id="user-content-️-mypage회원-정보-수정" class="anchor" aria-label="Permalink: ✔️ MyPage(회원 정보 수정)" href="#️-mypage회원-정보-수정"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<ul>
<li>로그인을 했을 때 수정이 가능하고, 로그인 시 생성되는 Session 정보를 토대로 회원 정보를 가져옴</li>
<li>ID와 이름을 수정을 못하고 나머지 정보는 수정 가능</li>
<li>주소 API 연동(회원 가입과 동일)</li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">💻 code</h3><a id="user-content--code-1" class="anchor" aria-label="Permalink: 💻 code" href="#-code-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<details>
<summary> MemberController.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//로그인 - 회원 가입 컨트롤러</span>
<span class="pl-c1">@</span><span class="pl-c1">RestController</span>(<span class="pl-s">"memberController"</span>)
<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s">"/movie"</span>)
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberController</span> {
		
	<span class="pl-c">//얘를 호출하면 MemberServiceImpl이 딸려 들어옴</span>
	<span class="pl-c1">@</span><span class="pl-c1">Resource</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberService</span> <span class="pl-s1">memberService</span>;

	<span class="pl-c">//마이 페이지</span>
	<span class="pl-c">// - 여기에 로그인 된 유저의 회원 정보를 불러온다.(getReadData)</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/mypage"</span>, <span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>, <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>}) 
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">myPage</span>(<span class="pl-smi">HttpServletRequest</span> <span class="pl-s1">request</span>, <span class="pl-smi">HttpServletResponse</span> <span class="pl-s1">response</span>
			,<span class="pl-smi">HttpSession</span> <span class="pl-s1">session</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
			
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
	
		<span class="pl-smi">MemberDTO</span> <span class="pl-s1">info</span>=(<span class="pl-smi">MemberDTO</span>)<span class="pl-s1">session</span>.<span class="pl-en">getAttribute</span>(<span class="pl-s">"customInfo"</span>);
		<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>=<span class="pl-s1">memberService</span>.<span class="pl-en">getReadData</span>(<span class="pl-s1">info</span>.<span class="pl-en">getId</span>());
		<span class="pl-s1">request</span>.<span class="pl-en">setAttribute</span>(<span class="pl-s">"dto"</span>, <span class="pl-s1">dto</span>);
			
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/mypage"</span>);
			
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}

	<span class="pl-c">//마이 페이지 처리(DB에 수정된 값 저장)</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/mypage_ok"</span>, <span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>, <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>}) 
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">myPage_ok</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>, <span class="pl-smi">HttpServletRequest</span> <span class="pl-s1">request</span>, <span class="pl-smi">HttpServletResponse</span> <span class="pl-s1">response</span>
			,<span class="pl-smi">HttpSession</span> <span class="pl-s1">session</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
			
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		<span class="pl-smi">MemberDTO</span> <span class="pl-s1">info</span>=(<span class="pl-smi">MemberDTO</span>)<span class="pl-s1">session</span>.<span class="pl-en">getAttribute</span>(<span class="pl-s">"customInfo"</span>);
		<span class="pl-s1">dto</span>.<span class="pl-en">setId</span>(<span class="pl-s1">info</span>.<span class="pl-en">getId</span>());
		<span class="pl-s1">memberService</span>.<span class="pl-en">updateMember</span>(<span class="pl-s1">dto</span>);
			
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"redirect:/main"</span>);
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//로그인 - 회원 가입 컨트롤러
@RestController(&quot;memberController&quot;)
@RequestMapping(&quot;/movie&quot;)
public class MemberController {
		
	//얘를 호출하면 MemberServiceImpl이 딸려 들어옴
	@Resource
	private MemberService memberService;

	//마이 페이지
	// - 여기에 로그인 된 유저의 회원 정보를 불러온다.(getReadData)
	@RequestMapping(value = &quot;/mypage&quot;, method = {RequestMethod.POST, RequestMethod.GET}) 
	public ModelAndView myPage(HttpServletRequest request, HttpServletResponse response
			,HttpSession session) throws Exception {
			
		ModelAndView mav = new ModelAndView();
	
		MemberDTO info=(MemberDTO)session.getAttribute(&quot;customInfo&quot;);
		MemberDTO dto=memberService.getReadData(info.getId());
		request.setAttribute(&quot;dto&quot;, dto);
			
		mav.setViewName(&quot;member/mypage&quot;);
			
		return mav;
	}

	//마이 페이지 처리(DB에 수정된 값 저장)
	@RequestMapping(value = &quot;/mypage_ok&quot;, method = {RequestMethod.POST, RequestMethod.GET}) 
	public ModelAndView myPage_ok(MemberDTO dto, HttpServletRequest request, HttpServletResponse response
			,HttpSession session) throws Exception {
			
		ModelAndView mav = new ModelAndView();
		MemberDTO info=(MemberDTO)session.getAttribute(&quot;customInfo&quot;);
		dto.setId(info.getId());
		memberService.updateMember(dto);
			
		mav.setViewName(&quot;redirect:/main&quot;);
		return mav;
	}
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> MemberServiceImpl.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//MemberService 인터페이스를 구현한 Class</span>
<span class="pl-c1">@</span><span class="pl-c1">Service</span>(<span class="pl-s">"memberService"</span>) <span class="pl-c">//객체 생성</span>
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberServiceImpl</span> <span class="pl-k">implements</span> <span class="pl-smi">MemberService</span> {
	
	<span class="pl-c1">@</span><span class="pl-c1">Autowired</span> <span class="pl-c">////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberMapper</span> <span class="pl-s1">memberMapper</span>; <span class="pl-c">//의존성 주입</span>
		
	<span class="pl-c">// 마이 페이지(회원 정보 수정)</span>
	<span class="pl-c1">@</span><span class="pl-c1">Override</span>
	<span class="pl-k">public</span> <span class="pl-smi">void</span> <span class="pl-en">updateMember</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		<span class="pl-s1">memberMapper</span>.<span class="pl-en">updateMember</span>(<span class="pl-s1">dto</span>);
	}
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//MemberService 인터페이스를 구현한 Class
@Service(&quot;memberService&quot;) //객체 생성
public class MemberServiceImpl implements MemberService {
	
	@Autowired ////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.
	private MemberMapper memberMapper; //의존성 주입
		
	// 마이 페이지(회원 정보 수정)
	@Override
	public void updateMember(MemberDTO dto) throws Exception {
		memberMapper.updateMember(dto);
	}
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> memberMapper.xml </summary>
<div class="highlight highlight-text-xml notranslate position-relative overflow-auto"><pre>&lt;?<span class="pl-ent">xml</span><span class="pl-e"> version</span>=<span class="pl-s"><span class="pl-pds">"</span>1.0<span class="pl-pds">"</span></span><span class="pl-e"> encoding</span>=<span class="pl-s"><span class="pl-pds">"</span>UTF-8<span class="pl-pds">"</span></span>?&gt;
&lt;!<span class="pl-ent">DOCTYPE</span> <span class="pl-e">mapper</span>
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd"&gt;

&lt;<span class="pl-ent">mapper</span> <span class="pl-e">namespace</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.mapper.MemberMapper<span class="pl-pds">"</span></span>&gt;

<span class="pl-c"><span class="pl-c">&lt;!--</span> 하나의 유저 정보 가져오기(세션, 마이페이지 수정할때 User 정보 불러오기) <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">select</span> <span class="pl-e">id</span>=<span class="pl-s"><span class="pl-pds">"</span>getReadData<span class="pl-pds">"</span></span> <span class="pl-e">parameterType</span>=<span class="pl-s"><span class="pl-pds">"</span>String<span class="pl-pds">"</span></span> <span class="pl-e">resultType</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.dto.MemberDTO<span class="pl-pds">"</span></span>&gt;
	select id,name,pwd,email1,email2,roadFullAddr,birth_year,birth_month,birth_day
	from moviemember where id = #{id}
&lt;/<span class="pl-ent">select</span>&gt;

<span class="pl-c"><span class="pl-c">&lt;!--</span> 회원 정보 수정(MyPage) <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">update</span> <span class="pl-e">id</span>=<span class="pl-s"><span class="pl-pds">"</span>updateMember<span class="pl-pds">"</span></span> <span class="pl-e">parameterType</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.dto.MemberDTO<span class="pl-pds">"</span></span>&gt;
	update moviemember set pwd=#{pwd},email1=#{email1},email2=#{email2},roadFullAddr=#{roadFullAddr},birth_year=#{birth_year},birth_month=#{birth_month},birth_day=#{birth_day}
	where id = #{id}
&lt;/<span class="pl-ent">update</span>&gt;
&lt;/<span class="pl-ent">mapper</span>&gt;</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="<?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?>
<!DOCTYPE mapper
PUBLIC &quot;-//mybatis.org//DTD Mapper 3.0//EN&quot;
&quot;http://mybatis.org/dtd/mybatis-3-mapper.dtd&quot;>

<mapper namespace=&quot;com.finalProject.mapper.MemberMapper&quot;>

<!-- 하나의 유저 정보 가져오기(세션, 마이페이지 수정할때 User 정보 불러오기) -->
<select id=&quot;getReadData&quot; parameterType=&quot;String&quot; resultType=&quot;com.finalProject.dto.MemberDTO&quot;>
	select id,name,pwd,email1,email2,roadFullAddr,birth_year,birth_month,birth_day
	from moviemember where id = #{id}
</select>

<!-- 회원 정보 수정(MyPage) -->
<update id=&quot;updateMember&quot; parameterType=&quot;com.finalProject.dto.MemberDTO&quot;>
	update moviemember set pwd=#{pwd},email1=#{email1},email2=#{email2},roadFullAddr=#{roadFullAddr},birth_year=#{birth_year},birth_month=#{birth_month},birth_day=#{birth_day}
	where id = #{id}
</update>
</mapper>" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path ᴰ="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<div class="markdown-heading"><h3 class="heading-element">📷 View</h3><a id="user-content—view-1" class="anchor" aria-label="Permalink: 📷 View" href="#-view-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path ᴰ="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<details>
<summary> Image </summary>
<p><img src="https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/raw/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80.png" alt="마이 페이지 화면"></p>
</details>