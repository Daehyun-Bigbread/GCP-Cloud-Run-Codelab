# 🚀 GCP Event-Driven Cloud Run Functions (2nd Gen)

본 프로젝트는 Google Cloud Platform의 2세대 Cloud Run Functions를 활용하여, **Cloud Storage의 이벤트를 감지하고 실시간으로 데이터를 처리하는 서버리스 아키텍처**를 구현한 예제입니다.

## 🏗 아키텍처 구조 (Workflow)

파일이 스토리지에 업로드되어 최종 로그가 남기까지의 과정은 다음과 같습니다.

1.  **Event Source**: 사용자가 `Cloud Storage` 버킷에 파일을 업로드합니다.
2.  **Event Capture**: `Eventarc`가 버킷 내의 `object.v1.finalized`(생성 완료) 이벤트를 감지합니다.
3.  **Message Transport**: 감지된 이벤트는 내부적으로 `Cloud Pub/Sub`을 통해 전달됩니다.
4.  **Target Trigger**: `Cloud Run Functions`가 이벤트를 수신하여 정의된 로직을 실행합니다.
5.  **Logging**: 함수 내부에서 파일 이름, 버킷 정보 등 메타데이터를 추출하여 `Cloud Logging`에 기록합니다.

---

## 🛠 주요 기술 및 개념

### 1. Cloud Run Functions (2nd Gen)
- 기존 Cloud Functions 대비 더 긴 제한 시간, 향상된 성능, 그리고 Cloud Run의 컨테이너 기술을 기반으로 하는 2세대 서버리스 환경입니다.
- **Functions Framework**: HTTP 요청이나 CloudEvent를 표준화된 방식으로 처리하기 위한 오픈소스 라이브러리를 사용합니다.

### 2. Eventarc 트리거
- 90개 이상의 Google Cloud 소스에서 발생하는 이벤트를 느슨하게 결합된(loosely coupled) 방식으로 전달하는 서비스입니다.
- 필터링 기능을 통해 특정 버킷(`bucket`)과 특정 행위(`type`)에만 반응하도록 정밀하게 제어합니다.

### 3. IAM & Service Account
- 최소 권한 원칙(Principle of Least Privilege)에 따라 서비스 간 통신 권한을 관리합니다.
- `Eventarc Service Agent`와 `Pub/Sub Publisher` 권한 설정을 통해 보안이 강화된 이벤트 파이프라인을 구축합니다.

---

## 💻 주요 코드 구현

### CloudEvent 핸들러 (`index.js`)
GCS 이벤트를 인자로 받아 파일의 메타데이터를 추출하는 핵심 로직입니다.

```javascript
const functions = require("@google-cloud/functions-framework");

/**
 * Cloud Storage 이벤트를 수신하여 실행되는 함수
 * @param {object} cloudEvent Eventarc로부터 전달된 이벤트 데이터
 */
functions.cloudEvent("helloGCS", (cloudEvent) => {
    const file = cloudEvent.data;
    console.log(`Event ID: ${cloudEvent.id}`);
    console.log(`Bucket: ${file.bucket}`);
    console.log(`File: ${file.name}`);
});

```

---

## 🚀 배포 및 확인 가이드

### 서비스 배포 (CLI)

소스 코드를 빌드하여 Cloud Run 서비스로 배포합니다.

```powershell
gcloud beta run deploy [SERVICE_NAME] `
  --source . `
  --function helloGCS `
  --region us-central1 `
  --no-allow-unauthenticated

```

### 이벤트 트리거 연결

버킷과 함수를 Eventarc로 연결합니다.

```powershell
gcloud eventarc triggers create [TRIGGER_NAME] `
  --location=us-central1 `
  --destination-run-service=[SERVICE_NAME] `
  --destination-run-region=us-central1 `
  --event-filters="type=google.cloud.storage.object.v1.finalized" `
  --event-filters="bucket=[BUCKET_NAME]" `
  --service-account=[SERVICE_ACCOUNT_ADDRESS]

```

---

## 📊 기대 효과

* **서버리스 비용 절감**: 상시 가동 서버 없이 이벤트 발생 시에만 리소스를 할당하여 비용 효율성을 극대화합니다.
* **확장성**: 대량의 파일 업로드 이벤트 발생 시 Cloud Run의 자동 스케일링 기능을 통해 안정적으로 처리할 수 있습니다.

```