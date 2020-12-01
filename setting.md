## OpenGL
```
OpenGL 은 플랫폼에 종속되는게 아니기 때문에
창 생성과 같은 관리, context 생성등을 지원하지 않는다

사용할 플랫폼을 지원하는 라이브러리를 사용해주어야한다.
플랫폼 독립적인 라이브러리로는 GLFW, SFML, SDL, FreeGLUT 등이 있다.
```
## setting

- 교재의 예제 코드를 실행해보려고 하는데 어떻게 실행하지??

> 사실 OpenGL은 API는 인터페이스와 기능의 명세일 뿐이라, 실제 그 구현체인 라이브러리는 하나의 플랫폼에도 여럿 존재할 수 있고, 플랫폼 마다도 구현이 달라서 디바이스 컨텍스트 생성 따위의 부분이 플랫폼마다 모두 달라 완전한 크로스플랫폼은 아니다. 이 때문에 실제로 화면에 뭔가를 나타내려면 대체로 추가 라이브러리를 사용해야 한다.
- 나무 위키에서는 GLFW 로 화면을 구동하고 glad 라이브러리로 시작하라고 한다.
- ❗  OpenGL 이 context, 창 관리, 사용자 입력 등의 메커니즘을 제공하지 않기 때문에 GLFW 같은 라이브러리를 사용해준다. 


## GLFW
> [GLFW - wiki](https://en.wikipedia.org/wiki/GLFW)
- GLFW 는 OpenGL 을 사용하기위해 사용하는 가벼운 유틸리티 라이브러리
- 그래픽 프레임 워크임
- 개발자들에게 window 와 OpenGL context 를 생성하고 관리하도록 해준다.
- 키보드, 마우스 등의 입력을 처리할 수 있는 기능을 제공한다.

### OpenGL Context??  
> [OpenGl Context doc](https://www.khronos.org/opengl/wiki/OpenGL_Context)  
```
많은 의미를 가지고 있다?
context 는 OpenGL 의 인스턴스와 관련된 상태들을 저장한다.
context 를 모든 OpenGL 을 가지고 있는 객체라고 생각하면된다.
context 가 파괴되면 OpenGL 또한 파괴된다.

```
## GLEW
```
다양한 버전의 OpenGL 버전을 사용하기 위해서 사용한다.
OpenGL 3.2 이상의 API 를 사용하려면 GLEW 를 새용해야한다고한다.
```
### 그래서 나 뭘로 써야되??? 

- [세팅1](https://manufacture.tistory.com/5)
- [세팅2](https://webnautes.tistory.com/1102)
- [세팅3](https://webnautes.tistory.com/1103)
glew, glfw 현재 환경 64 비트에 맞게 다운로드하고 라이브러리, 헤더파일 프로젝트에 넣기
경로 설정 해주기


# vscode

- 개인적으로 visual studio 보다 vscode 가 더 사용하기 편해서 사용

### CMake
- CMAKE_MINIMUM_REQUIRED()
> cmake 에서 사용되는 최소 버전

- SET( <변수이름> <값> )
> cmake file 에서 사용되는 변수를 지정할 수 있음  
> ${변수이름} 으로 사용  

- PROJECT(<프로젝트이름>)
> 프로젝트의 이름을 설정  

- SET( <값> )
> 