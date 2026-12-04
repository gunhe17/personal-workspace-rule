# personal-workspace-rule

```
domain/       도메인별 묶음
service/      계속 운영하는 것
project/      끝이 있는 작업
laboratory/   실험
.common/      함께 쓰는 것
legacy/       삭제 대기
```

## 계층

```
<종류>/<이름>/<칸>/<이름>
```

칸은 `<종류>/`(코드), `document/`, `.backup/` 셋이다. 도메인 안에서도 같은 계층을 반복한다.

```
project/survey-scan/project/survey-scan/
domain/imomtae/service/imomtae-app-api/service/imomtae-app-api/
```

## 규칙

- 계층을 건너뛰지 않는다.
- 빈 칸은 만들지 않는다.
- 지울 것은 `.legacy/`에 두었다가 지운다. *휴지통과 같은 쓰임세
