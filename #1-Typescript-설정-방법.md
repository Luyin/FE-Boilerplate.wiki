# 패키지 설치
```
npm install --save-dev typescript
```
# 커맨드 라인 툴
```
// -p 옵션은 컴파일에 사용할 tsconfig 파일을 선택할 수 있게 해준다.
tsc -p ./config/typescript/tsconfig.prod.json
```
# 설정 파일 설명
json 파일을 사용 한다.

## 기본 구조
tsconfig.json의 기본 구조에 대해서 다루어 본다.

* compilerOptions(중요)
    * 컴파일 옵션에 대해서 다룬다.
* include
    * 컴파일 대상의 파일들을 지정한다.
* exclude
    * 컴파일에 배제할 대상들을 지정한다.
```javascript
// tsconfig.json
{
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
## 상세 구조
### compilerOptions
typescript의 컴파일 설정에 관한 부분으로 가장 중요하다.

크게 4부분으로 나뉜다.

1. 컴파일 관련 설정 (중요)
2. 타입 체크 설정
3. 소스맵 설정

#### 기본 옵션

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

#### 타입 체크 설정

활성화 시, 컴파일 타임에 에러가 발생한다.
```
{
    "compilerOptions": {
       "strict": true,                       // All 타입 체크 옵션 On/Off 
       "noImplicitAny": true,                // any 타입 사용 금지
       "strictNullChecks": true,             // null 과 undefined 를 엄격하게 구분
       "strictFunctionTypes": true,          // ?????
       "strictBindCallApply": true,          // bind, call, apply를 사용하더라도 원래 함수의 parameter 유효성 체크한다.
       "strictPropertyInitialization": true, // class 필드의 초기화 유무 엄격하게 확인
       "noImplicitThis": true,               // this의 명시적 타입을 체크
       "alwaysStrict": true,                 // All 타입 체크를 수행하고 모든 SourceCode에 use strict 을 삽입한다.
    }
}
```