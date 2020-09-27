시작하는 과정에서부터 너무 많이 삐걱 거렸습니다. 좀 더 열심히 하겠습니다.
1. registerForm.jsp
로그인 폼을 복사해 아이디,비밀번호, 이름, 성별 ,이메일 칸을 만들어주었다.
2. DoRegister.java
doLogin.java를 복사하여 register로바꿔준후
아이디, 비밀번호, 이름, 성별, 이메일을 request.getParameter로 받고 addCustomer에 저장해준후
registerSuccess 페이지에도 정보들을 보내주었다.
3. registerSuccess.jsp
정보들을 받은후 출력하도록 완성하였다.