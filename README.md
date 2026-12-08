# COC Calculator

> 클래시 오브 클랜에서 장인 포션을 썼을 때 업그레이드가 언제 끝나는지 계산해 주는 모바일 앱

## 소개

클래시 오브 클랜의 건물과 영웅 업그레이드는 며칠에서 수십 일이 걸립니다. 장인 포션을 여러 개 쓰면 완료 시각이 앞당겨지는데, 게임 화면만으로는 "그래서 정확히 언제 끝나는지" 알기 어렵습니다. 완료 시각이 잠든 시간이나 일하는 시간에 걸리면 장인이 쉬게 돼 그만큼 손해입니다.

기준 시각, 남은 업그레이드 시간, 사용할 장인 포션 개수를 넣으면 완료 시각까지 남은 시간을 계산하고 1초마다 갱신해 보여 줍니다.

| 항목 | 내용 |
|:---|:---|
| 기간 | 2025.11 |
| 형태 | 개인 프로젝트 (기획, 디자인, 개발) |
| 플랫폼 | iOS, Android (React Native / Expo) |

## 주요 기능

- **기준 시각 입력**: 날짜와 시간을 고르는 피커. iOS는 휠, Android는 기본 다이얼로그로 표시
- **소요 시간 입력**: 일(0 ~ 30), 시(0 ~ 23), 분(0 ~ 59) 휠 피커
- **포션 개수 입력**: 1 ~ 100개 휠 피커
- **완료 시각 계산**: 포션 개수만큼 단축한 완료 시각을 구해 남은 시간을 "N일 N시간 N분 남음"으로 표시
- **카운트다운**: 남은 시간을 1초마다 다시 계산하고, 0이 되면 완료 표시

### 계산식

```text
실제 소요 시간 = max(0, 원래 소요 시간 − 포션 개수 × 10시간)
완료 시각     = 기준 시각 + 실제 소요 시간
```

## 기술 스택

| 영역 | 기술 |
|:---|:---|
| Framework | React Native 0.81, Expo 54, Expo Router 6 |
| Language | TypeScript |
| UI | React Native StyleSheet, `@react-native-picker/picker`, `@react-native-community/datetimepicker`, 커스텀 폰트(Mulish) |
| Design | Figma |
| Build | EAS Build |

## 구현 메모

### 피커 상태를 컴포넌트 안으로 분리

처음에는 메인 화면 하나가 세 피커의 모달 열림 상태와 입력값을 모두 들고 있었습니다. `TimePickerInput`, `PotionPickerInput`, `DurationPickerInput`으로 나누고 모달 상태는 각 컴포넌트가 직접 관리하게 했습니다. 메인 화면은 확정된 값만 콜백(`onTimeChange`, `onCountChange`, `onDurationChange`)으로 받습니다.

### Figma 시안을 React Native 레이아웃으로 다시 작성

Figma에서 내보낸 코드는 절대 좌표와 고정 픽셀 기반이라 기기마다 깨졌습니다. Flexbox 기반 `StyleSheet`로 다시 작성하고 `SafeAreaView`로 노치와 상태 표시줄 영역을 피했습니다.

### 폰트 로딩 전 렌더링 지연

커스텀 폰트가 로드되기 전에 화면이 그려지면 글자가 깜빡입니다. 루트 레이아웃(`app/_layout.tsx`)에서 `useFonts`로 로딩을 기다렸다가 화면을 그립니다.

### 소요 시간 타입 정의

소요 시간은 `{ days, hours, minutes }` 형태의 `Duration` 타입으로 정의해 부모와 자식 컴포넌트 사이에서 같은 타입을 씁니다.

## 시작하기

```bash
npm install
npx expo start
```

터미널에 뜨는 QR 코드를 Expo Go 앱으로 찍거나, `a`(Android 에뮬레이터) 또는 `i`(iOS 시뮬레이터)를 누릅니다.

## 폴더 구조

```text
.
├── app/
│   ├── _layout.tsx        # 루트 레이아웃, 폰트 로딩
│   └── (tabs)/index.tsx   # 메인 화면, 계산과 카운트다운
├── components/
│   ├── TimePickerInput.tsx
│   ├── DurationPickerInput.tsx
│   └── PotionPickerInput.tsx
├── assets/                # 폰트, 이미지
└── eas.json               # EAS Build 설정
```

## 알려진 이슈와 개선 계획

- **단축 시간 계산**: 장인 포션은 1시간 동안 작업 속도를 10배로 올리므로 실제로 줄어드는 시간은 포션 1개당 9시간입니다. 현재 구현은 10시간을 빼고 있어 포션 개수만큼 1시간씩 오차가 생깁니다. 9시간으로 고칠 예정입니다.
- **완료 시각 표시**: 지금은 남은 시간만 보여 줍니다. 완료 날짜와 시각을 함께 표시할 계획입니다.
- **알림**: 완료 시각에 맞춘 로컬 알림 추가
