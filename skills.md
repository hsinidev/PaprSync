# PaprSync — Skills & Architecture Guide

## Category: AI Productivity — Single-Purpose "One Input → One Magic Output"

---

## Core Technical Skills

### CameraX Integration
```kotlin
val cameraProviderFuture = ProcessCameraProvider.getInstance(context)
val imageCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MAXIMIZE_QUALITY)
    .build()
// Bind to lifecycle
cameraProvider.bindToLifecycle(lifecycleOwner, cameraSelector, preview, imageCapture)
```

### Google ML Kit OCR
```kotlin
val recognizer = TextRecognition.getClient(TextRecognizerOptions.DEFAULT_OPTIONS)
val result = recognizer.process(inputImage).await()
val rawText = result.textBlocks.joinToString("\n") { it.text }
```

### AI Markdown Formatter (OpenAI GPT-4o)
```kotlin
data class OpenAIRequest(
    val model: String = "gpt-4o",
    val messages: List<Message>,
    val max_tokens: Int = 1000
)

val systemPrompt = """
You are a document formatter. Convert raw OCR text into clean Markdown.
Rules:
- Detect and add # for titles
- Convert list-like text to - bullet points  
- Detect action items and add [ ] checkbox prefix
- Preserve paragraph structure
- Return ONLY the Markdown, no explanation
""".trimIndent()
```

### Room Database Schema
```kotlin
@Entity(tableName = "scans")
data class ScanEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val imageUri: String,
    val rawText: String,
    val markdownText: String,
    val createdAt: Long = System.currentTimeMillis(),
    val title: String
)
```

### Data Architecture
```
data/
  camera/ CameraManager.kt
  ocr/ MlKitOcrProcessor.kt
  ai/ OpenAiFormatterService.kt, OpenAiApi.kt
  database/ ScanDatabase.kt, ScanDao.kt, ScanEntity.kt
  repository/ ScanRepositoryImpl.kt
  billing/ BillingManager.kt
domain/
  model/ Scan.kt
  repository/ ScanRepository.kt
  usecase/ ProcessScanUseCase.kt, GetScansUseCase.kt, ExportScanUseCase.kt
presentation/
  ui/screens/
    HomeScreen.kt         — Grid of recent scans + FAB
    CameraScreen.kt       — CameraX viewfinder
    ResultScreen.kt       — Photo + Markdown side by side
    HistoryScreen.kt      — Full scan history with search
    SettingsScreen.kt     — API key + subscription
  viewmodel/
    HomeViewModel.kt
    ScanViewModel.kt
```

### Key AndroidManifest Permissions
```xml
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES"/>
```

### Google Play Billing Integration
```kotlin
// Check subscription status on app launch
val purchaseResult = billingClient.queryPurchasesAsync(
    QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.SUBS)
        .build()
)
val isPro = purchaseResult.purchasesList.any { 
    it.products.contains("paprsync_pro_monthly") && it.purchaseState == Purchase.PurchaseState.PURCHASED
}
```

## Play Store Listing
- **Category**: Productivity
- **Icon**: Clean camera/document icon on midnight blue
- **Screenshots**: Show before (photo of notes) → after (clean Markdown) transformation
- **Short Description**: "Turn handwritten notes into perfect Markdown instantly"
- **Keywords**: notes scanner, OCR, markdown, notion, handwriting to text
- **Content Rating**: Everyone
- **Privacy Policy**: Required — camera and internet usage

## Revenue Projections
- Target: 10,000 downloads/month after ASO optimization
- Conversion rate: 3-5% to Pro
- Monthly Revenue Estimate: 300-500 subscribers × $4.99 = ~$1,500-$2,500/month
