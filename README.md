# personal-workspace-rule

```
domain/       도메인별 묶음
service/      계속 운영하는 것
project/      끝이 있는 작업
laboratory/   실험
document/     문서
.common/      함께 쓰는 것
.legacy/      삭제 대기 (휴지통과 같은 쓰임새)
```

## 계층

```
<분류>/<이름>
domain/<도메인>/<분류>/<이름>
```

분류는 `service`, `project`, `laboratory`, `document` 넷이다. `<이름>/`이 곧 저장소다.
`document/`만은 특정 항목에 딸리지 않은 문서를 바로 둘 수 있다.

```
✅ service/mindbom/
✅ document/mindbom/
✅ domain/insighter/document/취업규칙.pdf
✅ domain/imomtae/service/imomtae-app-api/
✅ domain/mindscope/document/mindanswer/
✅ service/ibom/ibom-converter/
❌ service/mindbom/service/mindbom/
❌ service/mindbom/document/
```

## 규칙

- 분류 아래로 계층을 더 만들지 않는다.
- 백업과 지울 것은 `.legacy/`에 두었다가 지운다.
- 약어를 쓰지 않는다.
