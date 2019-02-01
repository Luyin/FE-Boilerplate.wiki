NPM에서 Package내부에서 사용하는 모듈들의 읜존성을 명시할 때 ```package.json``` ```package-lock.json```을 사용한다.

## 자주 사용하는 명령어
* ```npm install --save-dev MODULE```
* ```npm install --save MODULE```
* ```npm install --save MODULE@VERSION```
* ```npm ls```
* ```npm outdated```

## 버전 명시 방법
* ```~version``` ~(틸드) 입력한 마지막 자리 내에서 최신버전을 가져온다.
* ```^version``` ^(캐럿) 모듈이 SemVer 규약을 따른다는 전제 하에 Minor, Patch 버전의 업데이트만 허용한다.
    * ```npm install --save, npm install --save-dev```을 하면 기본적으로 사용되는 방식
* ```version``` 정확하게 일치해야합니다.
* ```>version``` 보다 커야 한다.
* ```>=version``` 같거나 커야 합니다.
* ```<version```
* ```<=version```
* ```1.2.x 1.2.0, 1.2.1 등.``` 그러나 1.3.0은 아니다.
* ```http://sometarballurl``` (로컬에서 다운로드하여 설치할 tarball의 URL 일 수 있음)
* ```*``` 모든 버전과 일치합니다.
* ```latest``` 최신 릴리스를 얻습니다.

## package-lock.json(패키지 잠금 파일) 존재의 이유

하위 모듈의 하위 모듈에 대한 dependencies 들을 제어 할수 없어서 패키지 잠금 파일을 만들게 된다.

A 모듈은 B 모듈에 의존성이 있고, B모듈은 C의존성이 있을 경우,
A를 설치하면 B,C 모두 설치 된다. 그런데 C 모듈에 대한 버전관리는 B모듈이 하므로 A가 C버전 설치에 대한 제어를 할 수 없다.
따라서, 동일한 package.json에 npm install을 해도, 다른 항상 다른 버전이 설치될 수도 있다.
이를 방지하기 위해, package-lock.json을 생성하여 node_modules의 트리를 고정 시킵니다.

