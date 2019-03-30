# 패키지 설치
```
npm install --save-dev tslint
```
# 커맨드 라인 툴
```
// --init 옵션은 defaullt tslint.json 파일을 생성해 준다.
tslint --init
```
# 설정 파일 설명
기본 설정 파일은 tslint.json 이다.

## 설정 파일 기본 구조
tslint.json의 기본 구조에 대해서 다루어 본다.

```
{
    "defaultSeverity": "error", //Severity Level을 어떤것으로 할지 지정, error, warning, off 값 허용
    "extends": [ //미리 rule들을 지정 해둔 preset 들의 사용 유무를 결정
        "tslint:recommended",    //기본 tslint preset
        "tslint-config-airbnb"
    ],
    "rules": {}, // *.ts, *.tsx 파일들에 적용할 rule들을 지정, 각각의 Rule은 Object로 지정한다.
    "jsRules": {}, // *.js, *.jsx 파일들에 적용할 rule 들을 지정
    "rulesDirectory": [] // 별도로 정의한 CustomeRule 파일들에 대한 경로
}
```