# 웹서비스설계 13주차 Docker 실습

최소 HTML과 Nginx를 사용해 이미지 빌드, 포트 매핑, 컨테이너 파일 격리, 재시작과 재생성, v1에서 v2로의 변경을 비교했다. 볼륨·바인드 마운트는 사용하지 않았다.

## 파일

- `Dockerfile`: `nginx:1.28-alpine`을 기본 이미지로 사용하고 HTML을 복사한다.
- `.dockerignore`: Dockerfile과 index.html만 빌드 컨텍스트에 포함한다.
- `index.html`: 최종 v2 HTML이다.
- `README.md`: 실행 방법과 변경 기록이다.

## 실행 환경과 포트

실습 환경은 macOS 26.2, Apple Silicon(arm64), Docker Desktop 4.101.0, Docker Client·Engine 29.10.1이다. 서버는 Linux/arm64였다.

| 컨테이너 | 이미지 | 호스트 주소 | 컨테이너 포트 |
| --- | --- | --- | --- |
| wsd13ko-a | wsd13ko:v1 | http://127.0.0.1:18381 | 80 |
| wsd13ko-b | wsd13ko:v1 | http://127.0.0.1:18382 | 80 |
| wsd13ko-v2 | wsd13ko:v2 | http://127.0.0.1:18383 | 80 |

Docker를 실행하고 이 파일들이 있는 폴더에서 명령을 실행한다. `docker version`에 Client와 Server가 모두 보여야 한다.

## v1 → v2 변경 기록

실습 시작 파일의 h1은 `<h1>Release v1 is online.</h1>`이었다. 실습 6에서 h1 문구만 `<h1>Release v2 is online.</h1>`으로 변경했다. 다른 HTML, Dockerfile, .dockerignore는 변경하지 않았다. 현재 저장된 파일은 v2이다.

v1 이미지 ID는 `dc2831d76fb5`, v2는 `6068bbcac920`이었다. 이미지 ID는 다시 빌드하면 달라질 수 있으므로 문자열 자체보다 두 버전의 관계를 비교한다. 실습 완료 후 두 이미지 태그와 컨테이너 3개를 정리했다.

## v1부터 재현하기

1. `index.html`의 h1 문구를 `Release v1 is online.`으로 바꾸고 저장한다.
2. 다음 명령으로 v1을 빌드하고 A를 실행한다.

```bash
docker pull nginx:1.28-alpine
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker image ls wsd13ko
docker inspect --format '{{.Id}}' wsd13ko-a
```

브라우저에서 http://127.0.0.1:18381 에 접속해 v1을 확인한다. `FROM`은 기본 이미지를 지정하고 `COPY`는 빌드 시점 HTML을 이미지 내부에 복사한다.

## 요청, 로그와 포트

브라우저에서 아래 두 주소를 차례로 열고 각각 한 번 새로고침한다.

- http://127.0.0.1:18381/?visit=1
- http://127.0.0.1:18381/?visit=2

```bash
docker logs --tail 30 wsd13ko-a
docker port wsd13ko-a
```

실제 실습에서는 두 주소 모두 최초 200, 새로고침 304였다. 304는 캐시 재검증 결과 변경이 없다는 응답이다. `/favicon.ico`의 404는 아이콘 파일이 없어서 발생했다. 포트 출력은 `80/tcp -> 127.0.0.1:18381`이었다.

## 중지와 시작

```bash
docker inspect --format '{{.Id}} {{.State.Status}}' wsd13ko-a
docker stop wsd13ko-a
docker ps -a --filter name=wsd13ko-
```

중지 중 http://127.0.0.1:18381/?step=3 에 새 요청을 보내 연결 실패를 확인한다. 그 화면과 ID를 저장한 뒤 다음을 실행한다.

```bash
docker start wsd13ko-a
docker inspect --format '{{.Id}} {{.State.Status}}' wsd13ko-a
```

같은 주소를 새로고침한다. 관찰 결과는 running → exited → running이고 ID는 유지됐다.

## A와 B의 파일 격리

```bash
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
docker inspect --format '{{.Name}} {{.Id}} {{.Image}}' wsd13ko-a wsd13ko-b
docker port wsd13ko-b
docker exec wsd13ko-a sh -c 'echo made-in-A > /tmp/note.txt'
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
docker inspect --format '{{.Name}} Mounts={{json .Mounts}}' wsd13ko-a wsd13ko-b
```

A는 `made-in-A`, B는 파일 없음 오류였다. 같은 이미지 ID라도 컨테이너 ID와 쓰기 계층이 달라 파일은 공유되지 않았다. 두 컨테이너 모두 `Mounts=[]`였다.

## 재시작과 재생성

실행 전에 예상 결과를 적고 다음을 실행한다.

```bash
docker inspect --format '{{.Id}}' wsd13ko-a
docker restart wsd13ko-a
docker inspect --format '{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

관찰 결과는 같은 ID와 파일 내용 유지였다. 증거를 보관한 뒤 실습 A를 삭제하고 다시 만든다.

```bash
docker stop wsd13ko-a
docker rm wsd13ko-a
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker inspect --format '{{.Name}} {{.Id}}' wsd13ko-a wsd13ko-b
docker exec wsd13ko-a cat /tmp/note.txt
```

기존 A의 ID는 `d0486b794be4`, 새 A는 `182bd6474fa6`였고 파일은 없었다. B의 ID `dae2883764ce`는 유지됐다. 볼륨·바인드 마운트 없이 컨테이너 쓰기 계층에 저장한 파일에 대한 결과이다.

## v2 빌드와 비교

로컬 HTML의 h1을 `Release v2 is online.`으로 바꾸고 저장한다. **빌드하기 전에** http://127.0.0.1:18381/?step=6 에 접속해 기존 A가 여전히 v1인지 확인한다.

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker image ls wsd13ko
docker ps --filter name=wsd13ko-
```

18381은 v1, http://127.0.0.1:18383 은 v2를 표시했다. 로컬 수정 → 새 이미지 빌드 → 새 이미지로 컨테이너 실행이 필요하며, 기존 A는 자동 교체되지 않는다.

현재 v2만 바로 확인하려면 위의 v2 빌드·실행 명령을 사용하면 된다.

## 증거 저장 후 정리

아래 이름이 본 실습에서 만든 자원인지 확인하고, 캡처와 출력을 보관한 후 실행한다.

```bash
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
docker image ls nginx
```

실제 정리 후 실습 목록은 비었고 Nginx 기본 이미지와 로컬 파일·기록·캡처는 남았다. v2만 실행했다면 만든 v2 컨테이너와 태그만 정리한다.

## AI 활용과 참고

Codex가 환경 준비, 빌드·컨테이너 생성·삭제, HTML 수정, 실행 출력 보관 및 예상·설명·문서 초안 작성을 도왔다. 학생은 안내된 확인 명령과 재시작 명령을 직접 실행하고 브라우저·터미널 결과를 확인·캡처했다. 자세한 실행 주체와 테스트 증거는 별도 보고서에 기록했다.

제공된 `Week13_Docker_Lab_KO.html`과 보고서 양식을 사용했다. 설치는 [Docker 공식 Mac 안내](https://docs.docker.com/desktop/setup/install/mac-install/)를 참고했다.
