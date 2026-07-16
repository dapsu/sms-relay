# sms-relay

특정 발신번호로 온 SMS를 지정한 대상으로 **수신 즉시** 자동 전달하는 개인용 안드로이드 앱.

> ⚠️ 개인 사용 목적. SMS 권한 정책상 Play 스토어 배포는 불가하며, 본인 기기에 직접 설치(사이드로딩)해서 쓴다.

## 동작 방식

`SMS_RECEIVED` 브로드캐스트를 앱의 `BroadcastReceiver`가 즉시 감지한다. 발신번호가 미리 지정한 감시 대상과 일치하면 지정한 곳으로 전달한다. 폴링이나 상주 프로세스가 없어 배터리 영향이 거의 없다.

```
[특정 번호 문자 수신] → BroadcastReceiver → 발신번호 확인 → 대상으로 전달
```

## 요구 사항

- Android 기기 (개발/테스트 대상: Galaxy S25 Ultra)
- Android Studio (빌드용)
- 전달 수단에 따라: 통신사 SMS 요금(재전송 시) 또는 텔레그램 봇 토큰 / SMTP 계정

## 권한

| 권한          | 용도                                     |
| ------------- | ---------------------------------------- |
| `RECEIVE_SMS` | 문자 수신 감지                           |
| `SEND_SMS`    | SMS 재전송 (전달 수단이 SMS일 때)        |
| `INTERNET`    | 텔레그램/이메일 전달 (해당 수단 선택 시) |

## 설정

감시 번호·대상 번호·토큰 등 민감 값은 코드에 넣지 않고 아래로 관리한다. (커밋 금지)

```
SOURCE_NUMBER=  # 감시할 발신 번호
TARGET_NUMBER=  # 전달 대상 번호
# 텔레그램 사용 시
TELEGRAM_TOKEN=
TELEGRAM_CHAT_ID=
```

## 빌드 & 설치

```bash
# 저장소 클론
git clone <repo-url>
cd sms-forwarder

# (스택 확정 후 채움)
# Android Studio에서 열어 빌드하거나 CLI로 빌드
# 생성된 APK를 기기에 설치
adb install app/build/outputs/apk/debug/app-debug.apk
```

설치 후 앱을 한 번 실행해 런타임 권한(SMS 등)을 승인한다.

## 상태

초기 셋업 단계. 아래 두 가지가 확정되면 본격 구현을 시작한다. 자세한 개발 지침은 [`CLAUDE.md`](./CLAUDE.md) 참고.

- 구현 스택: 네이티브 Kotlin (기본) / React Native
- 전달 수단: SMS 재전송 (기본) / 텔레그램 / 이메일

## 주의

- 전달 루프 방지: 대상 번호/자기 자신 발신은 필터에서 제외한다.
- OS 버전별 백그라운드 SMS 수신 제약은 실기기에서 확인 필요.
