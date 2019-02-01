NPM에서 Package내부에서 사용하는 모듈들의 읜존성을 명시할 때 ```package.json``` ```package-lock.json```을 사용한다.

## 버전 명시 방법
* ```~version``` ~(틸드) 입력한 마지막 자리 내에서 최신버전을 가져온다.
* ```^version``` ^(캐럿) 모듈이 SemVer 규약을 따른다는 전제 하에 Minor, Patch 버전의 업데이트만 허용한다.
    * ```npm install```을 하면 기본적으로 사용되는 방식
* ```version``` 정확하게 일치해야합니다.
* ```>version``` 보다 커야 한다.
* ```>=version``` 같거나 커야 합니다.
* ```<version```
* ```<=version```
* ```1.2.x 1.2.0, 1.2.1 등.``` 그러나 1.3.0은 아니다.
* ```http://sometarballurl``` (로컬에서 다운로드하여 설치할 tarball의 URL 일 수 있음)
* ```*``` 모든 버전과 일치합니다.
* ```latest``` 최신 릴리스를 얻습니다.

## package-lock.json 존재의 이유
