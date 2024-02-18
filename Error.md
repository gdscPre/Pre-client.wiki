<img width="497" alt="스크린샷 2024-02-17 164900" src="https://github.com/gdscPre/Pre-client/assets/125551867/097c9dee-bccc-4bc4-9761-0a276a395dae">

eslint랑 prettier를 설정하자마자 에러가 진짜 왕창 떴다…. ㅎ 이게 말이 되니

대부분 빠르게 해결할 수 있는 에러들이기를 바라며… ㅠㅠ 에러를 해결해보기로 한다

내가 autofix를 설정해놨어서 파일들을 다시 저장하면서 대부분의 오류들은 해결이 되었다.

근데 이건 왜 안 없어지지 ㅜㅜ

<img width="741" alt="스크린샷 2024-02-17 170118" src="https://github.com/gdscPre/Pre-client/assets/125551867/471991f3-8642-49e9-a56f-dda4ff511ca0">


# There should be no line break before or after '='  operator-linebreak

## Sol 1 (Solved!!)

일단 문제가 되는 Login.jsx 를 들여다 보기로 한다!

<img width="505" alt="스크린샷 2024-02-17 170409" src="https://github.com/gdscPre/Pre-client/assets/125551867/1e2b204e-b830-4681-8d27-8bd1ef2fee24">

원래 이렇게 생겼었는데

<img width="469" alt="스크린샷 2024-02-17 170722" src="https://github.com/gdscPre/Pre-client/assets/125551867/f79b107e-2831-406c-a8fa-799c0c87211e">

eslint의 `operator-linebreak` 설정을 찾아봐야겠다

<img width="413" alt="스크린샷 2024-02-17 171126" src="https://github.com/gdscPre/Pre-client/assets/125551867/d57c1f9b-76c6-450d-b938-e5f1e9bb27e5">

`operator-linebreak`설정이 없길래 `off` 으로 추가했다 

**해결!!**





