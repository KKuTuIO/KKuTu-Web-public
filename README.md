<p align="center">
  <a href="https://kkutu.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://cdn.kkutu.io/img/bi/bi_vertical_white.png">
      <img src="https://cdn.kkutu.io/img/bi/bi_vertical_main.png" alt="끄투리오" width="360">
    </picture>
  </a>
</p>

# KKuTuIO-Web

글자로 놀자, [끄투리오](https://kkutu.io)!

## 먼저 읽어 주세요

> [!WARNING]
> 실제 끄투리오 서비스 운영에 사용 중인 코드이므로, 끄투리오에 저작권이 있는 고유 리소스가 포함되어 있습니다. 코드를 가져다 쓰실 때는 해당 리소스를 반드시 제거하고 사용해 주세요.

> [!NOTE]
> - 프로젝트 외부에서 별도로 개발·운영 중인 일부 기능은 이 저장소에 포함되어 있지 않을 수 있습니다.
> - 별도의 기술 지원은 제공하지 않으며, 코드의 일부 또는 전체를 활용하는 과정에서 발생하는 모든 문제에 대해 끄투리오는 책임을 지지 않습니다.

## 소개

끄투리오의 웹 서버 소스 코드입니다. [horyu1234](https://github.com/horyu1234) 님의 [KKuTu-Web](https://github.com/KKuTu-Web)을 기반으로 제작되었으며, [JJoriping](https://github.com/JJoriping) 님의 [KKuTu](https://github.com/JJoriping/KKuTu) 게임 서버와 호환됩니다. 함께 구동할 수 있는 [게임 서버](https://github.com/KKuTuIO/KKuTu-Game/tree/public) 소스 코드 역시 공개되어 있습니다.

기존 KKuTu 웹 서버를 새로 구현하여, 게임 서버를 재구축하거나 각종 버그 수정 및 기능 패치를 진행할 때 소요되는 개발 리소스를 줄이고자 시작된 프로젝트입니다. 현재 끄투리오운영에서 관리하고 있습니다.

### 구성

| 항목       | 내용                                              |
| ---------- | ------------------------------------------------- |
| 언어       | Java 25 LTS, Kotlin 2.4.10                        |
| 프레임워크 | Spring Boot 4.1.1 (Spring Framework 7), Thymeleaf |
| 빌드       | Gradle Wrapper 9.7.1, pnpm                        |
| 프런트엔드 | `Frontpage`, `Frontpage-v5` (Svelte)              |

## 시작하기

### 준비물

- JDK 25
- Node.js와 pnpm
- PostgreSQL, Redis
- 게임 서버

### 설치

```sh
pnpm install && pnpm build   # 프런트엔드 빌드
./gradlew build              # 웹 서버 jar 빌드
```

데이터베이스 및 서버 연결 정보는 `src/main/resources/application.yml` 파일에서 각자의 환경에 맞춰 수정해 주세요.

## 라이선스

이 프로젝트는 여러 라이선스가 혼합되어 적용됩니다. 이용하시기 전에 아래 내용을 꼭 확인해 주시기 바랍니다.

- `src/main/resources` 경로의 파일 중 [JJoriping/KKuTu](https://github.com/JJoriping/KKuTu)에 포함된 파일들은 [GNU 일반 공중 사용 라이선스](https://github.com/JJoriping/KKuTu/blob/master/LICENSE)를 따릅니다.
- `src/main/kotlin`, `src/test` 디렉터리의 소스 코드와 리소스는 [GNU 아페로 일반 공중 사용 라이선스](LICENSE)가 적용됩니다. 일부 코드에는 별도의 원작자가 존재할 수 있으므로 자세한 기여 내역을 참고해 주세요.
- 끄투리오 서비스를 위해 새롭게 추가된 리소스와 모든 이미지 및 사운드 애셋에 대한 일체의 권리는 끄투리오운영에 있습니다.

### 저작자 표시

본 프로젝트를 기반으로 서비스를 운영할 경우, 웹페이지 하단(Footer) 등 사용자가 쉽게 확인할 수 있는 위치에 아래 문구를 반드시 명시해야 합니다. 별도의 오픈소스 고지 페이지를 마련하고 하단에서 해당 페이지로 링크를 연결하는 방식도 가능합니다.

```
본 서버는 horyu1234의 KKuTu-Web을 기반으로 하는 KKuTuIO의 KKuTu-Web을 기반으로 두고 있습니다.
```

원문의 취지와 의미를 해치지 않는 선에서 아래와 같은 형태로 수정하여 기재하셔도 무방합니다.

```
글자로 놀자! 끄투 온라인. 끄투는 JJoriping의 오픈소스 KKuTu를 기반으로 제작되었으며,
horyu1234의 KKuTu-Web을 기반으로 하는 KKuTuIO의 KKuTu-Web을 기반으로 두고 있습니다.
```

## 감사의 말

- [JJoriping](https://github.com/JJoriping): 끄투 원작자
- [horyu1234](https://github.com/horyu1234): KKuTu-Web 원작자
- [kdhkr](https://github.com/kdhkr), [Preta-Crowz](https://github.com/Preta-Crowz), 그리고 프로젝트에 힘을 보태주신 모든 기여자 분들
