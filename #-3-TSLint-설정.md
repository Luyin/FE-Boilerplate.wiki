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
    "defaultSeverity": "error",
    "extends": [
        "tslint:recommended"
    ],
    "jsRules": {},
    "rules": {},
    "rulesDirectory": []
}
```