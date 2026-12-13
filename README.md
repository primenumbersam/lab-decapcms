# Hugo Ecommerce Boilerplate (Netlify + Decap CMS)

- Site: https://lab-decapcms.netlify.app/
- Repo: https://github.com/primenumbersam/lab-decapcms.git

Go 언어 기반 Hugo SSG와 Decap CMS, Netlify를 조합한 미니멀 ecommerce 테마 보일러플레이트입니다.

## 스택 및 버전

- Hugo: `0.172.2` ([netlify.toml](./netlify.toml))
- Decap CMS: `^3.19.0` ([static/admin/index.html](./static/admin/index.html))
- Deploy: Netlify (`git-gateway` + Identity)

## 로컬 개발

```bash
hugo server
```

로컬 서버 실행 후 `http://localhost:1313`에서 확인합니다.

## Netlify 및 Decap CMS 설정

1. Netlify에서 저장소를 연결하여 배포합니다 (`netlify.toml` 자동 인식).
2. Site configuration > Identity > Enable Identity 활성화.
3. Identity > Services > Git Gateway > Enable Git Gateway 활성화.
4. Identity > Invite users로 관리자 초대 후 `/admin/` 경로로 접속합니다.
