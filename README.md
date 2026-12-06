# 우리 가족 (family)

가족이 함께 쓰는 앱을 모아 두는 저장소입니다. `daily-radar`(나만의 앱)와 같은 레벨로 분리했습니다.

- 사이트: https://teri7425.github.io/family/
- 가족 일정표: https://teri7425.github.io/family/family-desk/

## Family Desk

아빠·엄마·딸 세 사람이 함께 보고 함께 고치는 가족 공유 일정표입니다.

- Firebase Realtime Database에 연결하면 폰마다 실시간으로 같은 일정이 보입니다. 연결 전에는 그 브라우저에만 저장됩니다.
- 가족 폰에는 `?db=<Firebase 주소>`가 붙은 공유 링크로 한 번만 열면 주소가 기억되어, 다음부터는 그냥 앱만 열면 됩니다. 허브 첫 화면의 ‘가족에게 보낼 공유 링크’에서 만들 수 있습니다.
- Chrome 메뉴의 ‘앱 설치’로 홈 화면에 앱처럼 설치됩니다.
- 대한민국 법정공휴일·대체공휴일이 달력에 표시됩니다.

## 이전 안내

기존 `teri7425.github.io/daily-radar/family-desk/` 주소는 이곳으로 자동 이동합니다. 주소 뒤의 `?db=` 값도 그대로 유지됩니다.

## 구조

```
/                     가족 앱 허브
/family-desk/         Family Desk (가족 일정표)
```
