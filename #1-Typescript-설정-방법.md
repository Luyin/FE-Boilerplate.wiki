# 패키지 설치
```
npm install --save-dev typescript
```
# 커맨드 라인 툴
```
// -init 옵션은 defaullt tsconfig.json 파일을 생성해 준다.
tsc -init

// -p 옵션은 컴파일에 사용할 tsconfig 파일을 선택할 수 있게 해준다.
tsc -p ./config/typescript/tsconfig.prod.json
```
# 설정 파일 설명
기본 설정 파일은 프로젝트 tsconfig.json 이다.

## 설정 파일 기본 구조
tsconfig.json의 기본 구조에 대해서 다루어 본다.

* extends
    * tsconfig.json 파일을 합성해 준다.
    * tsconfig를 base, dev, prod 버전으로 구분해서 사용할때 사용한다. 
* compilerOptions(중요)
    * 컴파일 옵션에 대해서 다룬다.
* include
    * 컴파일 대상의 파일들을 지정한다.
* exclude
    * 컴파일에 배제할 대상들을 지정한다.

> include, exclude, compilerOptions.baseUrl 에서 사용하는 relative path는 tsconfig.json 파일 위치를 root 경로로 사용한다.

```javascript
// tsconfig.json
{
    "extends": "./tsconfig.base"
    "compilerOptions": {
        "target": "es5",
        "module": "umd",
        "lib": [
            "dom",
            "es2018"
        ],
    },
    "include": [
        "src/**/*"
    ],
    "exclude": [
        "node_modules",
        "bower_components",
        "dist",
        "**/*.spec.ts"
    ]
  }
```
## 설정 파일 상세 구조
### compilerOptions
typescript의 컴파일 설정에 관한 부분으로 가장 중요하다.

크게 4부분으로 나뉜다.

1. 컴파일 관련 설정 (중요)
2. 타입 체크 관련 설정
3. 디버깅 관련 설정

#### 컴파일 관련 옵션

```
{
    "compilerOptions": {
        "target": "es5",        // 결과물의 ecmascript 버전
        "module": "umd",        // 결과물의 모듈화 방법
        "outDir": "dist",       // 결과물이 저장될 relative path
        "baseUrl": "src",       // import 구문 사용시 모듈을 찾기 시작하는 위치
        "lib": ["dom"],         // 컴파일에 포함될 library
        "types": ["node"],      // 컴파일에 포함될 module
        "esModuleInterop": true // babel, webpack과 런타임 동일한 동작을 위한 설정
    }
}
```

#### 타입 체크 관련 설정

활성화 시, 컴파일 타임에 에러가 발생한다.
```
{
    "compilerOptions": {
       "strict": true,                       // All 타입 체크 옵션 On/Off 
       "noImplicitAny": true,                // any 타입 사용 금지
       "noUnusedLocals": true,               // 지역 변수 미사용시 error
       "noUnusedParameters": true,           // 함수 파라미터 미사용시 error
       "noImplicitReturns": true,            //함수에 리턴이 없을시 error
       "noFallthroughCasesInSwitch" : true,  // switch 문에 문제가 있을시 error
       "strictNullChecks": true,             // null 과 undefined 를 엄격하게 구분
       "strictFunctionTypes": true,          // ?????
       "strictBindCallApply": true,          // bind, call, apply를 사용하더라도 원래 함수의 parameter 유효성 체크한다.
       "strictPropertyInitialization": true, // class 필드의 초기화 유무 엄격하게 확인
       "noImplicitThis": true,               // this의 명시적 타입을 체크
       "alwaysStrict": true,                 // All 타입 체크를 수행하고 모든 SourceCode에 use strict 을 삽입한다.
    }
}
```

#### 디버깅 관련 설정
```
{
    "compilerOptions": {
       "sourceMap": true,                   // '.map' 파일 생성 유무
       "declarationMap": true,              // 'd.ts' 파일에 대한 소스맵 생성 유무
       "removeComments": true,              // 주석 삭제 유무
       "noEmit": true,                      // 컴파일 실패 시 결과물 생성 유무
       "inlineSourceMap": true,             // 전체 소스맵을 하나의 파일로 묶을지 유무
       "inlineSources": true,               // 소스맵을 소스코드에 함께 포함시킬 지 유무
    }
}
```

# 모듈의 검색
typescript에서 모듈을 검색할 때, 아래의 조건에 따라 해당 경로에서 검색한다.

* Source Code의 현재 위치
* compilerOptions에 types 또는 typeRoots 옵션 사용 유무에 따라 나뉨.
    * 옵션을 사용하지 않았을 경우
        * node_modules/@types 아래에서 검색
    * 옵션을 사용했을 경우
        * compilerOptions.typeRoots 사용한 경우
              * typeRoots로 지정한 경로에서 검색
        * compilerOptions.types 사용한 경우
              * node_modules/@types 아래에서 types으로 지정한 모듈만 검색 가능