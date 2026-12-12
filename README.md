# MoA Infra
MoA(인플루언서 댓글 선착순 플리마켓) 배포 설정 레포.

## 레포 구성 (moamarket)
| 레포 | 내용 |
|---|---|
| [Backend](https://github.com/moamarket/Backend) | Spring Boot API, 기획과 설계 문서(`docs/`), 하네스 |
| [Frontend](https://github.com/moamarket/Frontend) | 모바일 웹 화면 |
| Infra (여기) | 배포 설정 |

## 배포 구조 (Backend ADR-011, D-46)
- 프론트는 Vercel. `/api`, `/images`는 Vercel rewrites로 EC2의 8080에 넘긴다 (Frontend `vercel.json`).
- EC2 한 대에서 이 레포의 `compose.yaml`로 스프링(운영 프로필)과 MySQL을 띄운다. MySQL 포트는 밖으로 열지 않는다.
- 로컬 개발용 MySQL(`compose.yaml`)은 `bootRun`이 쓰므로 Backend 레포에 따로 있다.
- 배포 전에 할 일은 Backend `docs/STATUS.md` 참고 (Flyway, 도서산간 목록).

## EC2 첫 배포
```
# Ubuntu, 도커와 compose 플러그인 설치 뒤
git clone https://github.com/moamarket/Backend.git
git clone https://github.com/moamarket/Infra.git
cd Infra
cp .env.example .env   # 비밀번호를 바꾼다
docker compose up -d --build
```
메모리 1GB 서버면 스왑 2GB를 먼저 켠다 (ADR-011 메모리 부족 시나리오).

## 업데이트
```
cd ~/Backend && git pull
cd ~/Infra && git pull && docker compose up -d --build app
```

## 처음 클론했다면
```
git config core.hooksPath .githooks
```
커밋 메시지 형식(`type : 변경`)과 develop, main 직접 푸시를 검사하는 hook이 켜진다.
