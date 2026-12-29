Last updated: 2026-12-07

# مكتبة runapi_omnihuman للغة APL

مكتبة runapi للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `runapi`.

## التثبيت

```
عمار مكتبة تحميل runapi_omnihuman
```

أو من داخل مشروعك:

```apl
استورد runapi
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `runapi`، فلازم تكون متسطبة:

```
pip install runapi-omnihuman
```

## الكلمات اللي بتضيفها

**231 عنصراً عربياً** (الدوال: 208، الثوابت: 23).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `رونابي_كور_إعداد_كونفيجور` | `runapi.core.config.configure` | دالة |
| `رونابي_كور_اكاونت_اكاونت` | `runapi.core.account.Account` | دالة |
| `رونابي_كور_اكاونت_اكاونت_بالانك` | `runapi.core.account.Account.balance` | دالة |
| `رونابي_كور_اكاونت_اكاونت_بالانك_ريسبونس` | `runapi.core.account.AccountBalanceResponse` | دالة |
| `رونابي_كور_اكاونت_اكاونت_بالانك_ريسبونس_بالانك_سينتس` | `runapi.core.account.AccountBalanceResponse.balance_cents` | دالة |
| `رونابي_كور_اكاونت_اكاونت_بالانك_ريسبونس_بونوس_بالانك_سينتس` | `runapi.core.account.AccountBalanceResponse.bonus_balance_cents` | دالة |
| `رونابي_كور_اكاونت_اكاونت_بالانك_ريسبونس_بيد_بالانك_سينتس` | `runapi.core.account.AccountBalanceResponse.paid_balance_cents` | دالة |
| `رونابي_كور_اكاونت_اكاونت_بالانك_ريسبونس_سبينت_سينتس_إجمالي` | `runapi.core.account.AccountBalanceResponse.spent_cents_total` | دالة |
| `رونابي_كور_اكاونت_اكاونت_بالانك_ريسبونس_سبينت_سينتس_تودي` | `runapi.core.account.AccountBalanceResponse.spent_cents_today` | دالة |
| `رونابي_كور_اكاونت_اكاونت_ريكورد` | `runapi.core.account.AccountRecord` | دالة |
| `رونابي_كور_اكاونت_اكاونت_ريكورد_اسم` | `runapi.core.account.AccountRecord.name` | دالة |
| `رونابي_كور_اكاونت_اكاونت_ريكورد_يد` | `runapi.core.account.AccountRecord.id` | دالة |
| `رونابي_كور_اكاونت_اكاونت_معلومات` | `runapi.core.account.Account.info` | دالة |
| `رونابي_كور_اكاونت_اكاونت_معلومات_ريسبونس` | `runapi.core.account.AccountInfoResponse` | دالة |
| `رونابي_كور_اكاونت_اكاونت_معلومات_ريسبونس_اسم` | `runapi.core.account.AccountInfoResponse.name` | دالة |
| `رونابي_كور_اكاونت_اكاونت_معلومات_ريسبونس_اكاونت` | `runapi.core.account.AccountInfoResponse.account` | دالة |
| `رونابي_كور_اكاونت_اكاونت_معلومات_ريسبونس_يد` | `runapi.core.account.AccountInfoResponse.id` | دالة |
| `رونابي_كور_اكاونت_اكاونت_معلومات_ريسبونس_يميل` | `runapi.core.account.AccountInfoResponse.email` | دالة |
| `رونابي_كور_اوث_ريسولف_ابي_مفتاح` | `runapi.core.auth.resolve_api_key` | دالة |
| `رونابي_كور_اوث_ريسولف_وبتيونال_ابي_مفتاح` | `runapi.core.auth.resolve_optional_api_key` | دالة |
| `رونابي_كور_بروفيدير_كلينت_بروفيدير_كلينت` | `runapi.core.provider_client.ProviderClient` | دالة |
| `رونابي_كور_بريسينج_بريسينج` | `runapi.core.pricing.Pricing` | دالة |
| `رونابي_كور_بريسينج_بريسينج_إنشاء_كوت` | `runapi.core.pricing.Pricing.create_quote` | دالة |
| `رونابي_كور_بريسينج_بريسينج_قائمة_ستشيدوليس` | `runapi.core.pricing.Pricing.list_schedules` | دالة |
| `رونابي_كور_بريسينج_بريسينج_كلينت` | `runapi.core.pricing.PricingClient` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول` | `runapi.core.pricing.PriceSchedule` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_اكتيون` | `runapi.core.pricing.PriceSchedule.action` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_اوتبوت_بريك_بير_1_م_سينتس` | `runapi.core.pricing.PriceSchedule.output_price_per_1m_cents` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_بريسينج_ستاتوس` | `runapi.core.pricing.PriceSchedule.pricing_status` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_بيلينج_إعداد` | `runapi.core.pricing.PriceSchedule.billing_config` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_بيلينج_ستراتيجي` | `runapi.core.pricing.PriceSchedule.billing_strategy` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_بيلينج_ونيت` | `runapi.core.pricing.PriceSchedule.billing_unit` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_ذاكرة_مؤقتة_اقرأ_بريك_بير_1_م_سينتس` | `runapi.core.pricing.PriceSchedule.cache_read_price_per_1m_cents` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_ذاكرة_مؤقتة_اكتب_1_ه_بريك_بير_1_م_سينتس` | `runapi.core.pricing.PriceSchedule.cache_write_1h_price_per_1m_cents` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_ذاكرة_مؤقتة_اكتب_5_م_بريك_بير_1_م_سينتس` | `runapi.core.pricing.PriceSchedule.cache_write_5m_price_per_1m_cents` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_ذاكرة_مؤقتة_اكتب_بريك_بير_1_م_سينتس` | `runapi.core.pricing.PriceSchedule.cache_write_price_per_1m_cents` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_سيرفيك` | `runapi.core.pricing.PriceSchedule.service` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_قائمة_ريسبونس` | `runapi.core.pricing.PriceScheduleListResponse` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_قائمة_ريسبونس_اس_من` | `runapi.core.pricing.PriceScheduleListResponse.as_of` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_قائمة_ريسبونس_بريك_ستشيدوليس` | `runapi.core.pricing.PriceScheduleListResponse.price_schedules` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_كاتالوج_ستاتوس` | `runapi.core.pricing.PriceSchedule.catalog_status` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_كورينسي` | `runapi.core.pricing.PriceSchedule.currency` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_موديل` | `runapi.core.pricing.PriceSchedule.model` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_ونيت_بريك_سينتس` | `runapi.core.pricing.PriceSchedule.unit_price_cents` | دالة |
| `رونابي_كور_بريسينج_بريك_ستشيدول_ينبوت_بريك_بير_1_م_سينتس` | `runapi.core.pricing.PriceSchedule.input_price_per_1m_cents` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت` | `runapi.core.pricing.PriceQuote` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_اس_من` | `runapi.core.pricing.PriceQuote.as_of` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_اكتيون` | `runapi.core.pricing.PriceQuote.action` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_بريسينج_ستاتوس` | `runapi.core.pricing.PriceQuote.pricing_status` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_ريسبونس` | `runapi.core.pricing.PriceQuoteResponse` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_ريسبونس_بريك_كوت` | `runapi.core.pricing.PriceQuoteResponse.price_quote` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_ريسيرفاتيون_اماونت_سينتس` | `runapi.core.pricing.PriceQuote.reservation_amount_cents` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_سيرفيك` | `runapi.core.pricing.PriceQuote.service` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_كورينسي` | `runapi.core.pricing.PriceQuote.currency` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_موديل` | `runapi.core.pricing.PriceQuote.model` | دالة |
| `رونابي_كور_بريسينج_بريك_كوت_يستيمات_باسيس` | `runapi.core.pricing.PriceQuote.estimate_basis` | دالة |
| `رونابي_كور_بولينج_بول_ونتيل_كومبليت` | `runapi.core.polling.poll_until_complete` | دالة |
| `رونابي_كور_خيارات_بولينج_خيارات` | `runapi.core.options.PollingOptions` | دالة |
| `رونابي_كور_خيارات_ريكويست_خيارات` | `runapi.core.options.RequestOptions` | دالة |
| `رونابي_كور_خيارات_كلينت_خيارات` | `runapi.core.options.ClientOptions` | دالة |
| `رونابي_كور_ريساورك_ريساورك` | `runapi.core.resource.Resource` | دالة |
| `رونابي_كور_ريساورك_ريساورك_سوبسكريب` | `runapi.core.resource.Resource.subscribe` | دالة |
| `رونابي_كور_ريسبونس_ابي_ريسبونس` | `runapi.core.response.ApiResponse` | دالة |
| `رونابي_كور_ريسبونس_ريسبونس_هيديرس` | `runapi.core.response.ResponseHeaders` | دالة |
| `رونابي_كور_ريسبونس_ريسبونس_هيديرس_إلى_قاموس` | `runapi.core.response.ResponseHeaders.to_dict` | دالة |
| `رونابي_كور_ريسبونس_ريسبونس_هيديرس_جلب` | `runapi.core.response.ResponseHeaders.get` | دالة |
| `رونابي_كور_فيليس_ديليتيد_ملف` | `runapi.core.files.DeletedFile` | دالة |
| `رونابي_كور_فيليس_ديليتيد_ملف_ديليتيد` | `runapi.core.files.DeletedFile.deleted` | دالة |
| `رونابي_كور_فيليس_ديليتيد_ملف_وبجيكت` | `runapi.core.files.DeletedFile.object` | دالة |
| `رونابي_كور_فيليس_ديليتيد_ملف_يد` | `runapi.core.files.DeletedFile.id` | دالة |
| `رونابي_كور_فيليس_فيليس_كلينت` | `runapi.core.files.FilesClient` | دالة |
| `رونابي_كور_فيليس_فيليس_كلينت_إنشاء` | `runapi.core.files.FilesClient.create` | دالة |
| `رونابي_كور_فيليس_فيليس_كلينت_إنشاء_ملف` | `runapi.core.files.FilesClient.create_file` | دالة |
| `رونابي_كور_فيليس_فيليس_كلينت_احذف_ملف` | `runapi.core.files.FilesClient.delete_file` | دالة |
| `رونابي_كور_فيليس_فيليس_كلينت_ريتريف` | `runapi.core.files.FilesClient.retrieve` | دالة |
| `رونابي_كور_فيليس_فيليس_كلينت_قائمة` | `runapi.core.files.FilesClient.list` | دالة |
| `رونابي_كور_فيليس_فيليس_كلينت_كونتينت` | `runapi.core.files.FilesClient.content` | دالة |
| `رونابي_كور_فيليس_ملف_قائمة` | `runapi.core.files.FileList` | دالة |
| `رونابي_كور_فيليس_ملف_قائمة_آخر_يد` | `runapi.core.files.FileList.last_id` | دالة |
| `رونابي_كور_فيليس_ملف_قائمة_أول_يد` | `runapi.core.files.FileList.first_id` | دالة |
| `رونابي_كور_فيليس_ملف_قائمة_بيانات` | `runapi.core.files.FileList.data` | دالة |
| `رونابي_كور_فيليس_ملف_قائمة_وبجيكت` | `runapi.core.files.FileList.object` | دالة |
| `رونابي_كور_فيليس_ملف_قائمة_يملك_مور` | `runapi.core.files.FileList.has_more` | دالة |
| `رونابي_كور_فيليس_ملف_وبجيكت` | `runapi.core.files.FileObject` | دالة |
| `رونابي_كور_فيليس_ملف_وبجيكت_بايتات` | `runapi.core.files.FileObject.bytes` | دالة |
| `رونابي_كور_فيليس_ملف_وبجيكت_بوربوس` | `runapi.core.files.FileObject.purpose` | دالة |
| `رونابي_كور_فيليس_ملف_وبجيكت_فيلينام` | `runapi.core.files.FileObject.filename` | دالة |
| `رونابي_كور_فيليس_ملف_وبجيكت_كريتيد_عند` | `runapi.core.files.FileObject.created_at` | دالة |
| `رونابي_كور_فيليس_ملف_وبجيكت_وبجيكت` | `runapi.core.files.FileObject.object` | دالة |
| `رونابي_كور_فيليس_ملف_وبجيكت_يد` | `runapi.core.files.FileObject.id` | دالة |
| `رونابي_كور_فيليس_ملف_وبجيكت_ينتهي_عند` | `runapi.core.files.FileObject.expires_at` | دالة |
| `رونابي_كور_فيليس_وبلود_ريسبونس` | `runapi.core.files.UploadResponse` | دالة |
| `رونابي_كور_فيليس_وبلود_ريسبونس_حجم_بايتات` | `runapi.core.files.UploadResponse.size_bytes` | دالة |
| `رونابي_كور_فيليس_وبلود_ريسبونس_كريتيد_عند` | `runapi.core.files.UploadResponse.created_at` | دالة |
| `رونابي_كور_فيليس_وبلود_ريسبونس_ملف_اسم` | `runapi.core.files.UploadResponse.file_name` | دالة |
| `رونابي_كور_فيليس_وبلود_ريسبونس_ميم_نوع` | `runapi.core.files.UploadResponse.mime_type` | دالة |
| `رونابي_كور_فيليس_وبلود_ريسبونس_ورل` | `runapi.core.files.UploadResponse.url` | دالة |
| `رونابي_كور_فيليس_وبلود_ريسبونس_ينتهي_عند` | `runapi.core.files.UploadResponse.expires_at` | دالة |
| `رونابي_كور_موديلس_أساس_موديل` | `runapi.core.models.BaseModel` | دالة |
| `رونابي_كور_موديلس_أساس_موديل_إلى_قاموس` | `runapi.core.models.BaseModel.to_dict` | دالة |
| `رونابي_كور_موديلس_أساس_موديل_ديج` | `runapi.core.models.BaseModel.dig` | دالة |
| `رونابي_كور_موديلس_أساس_موديل_ريسبونس_هيدير` | `runapi.core.models.BaseModel.response_header` | دالة |
| `رونابي_كور_موديلس_أساس_موديل_فروم_قاموس` | `runapi.core.models.BaseModel.from_dict` | دالة |
| `رونابي_كور_موديلس_أساس_موديل_كويرك` | `runapi.core.models.BaseModel.coerce` | دالة |
| `رونابي_كور_موديلس_تاسك_ريسبونس` | `runapi.core.models.TaskResponse` | دالة |
| `رونابي_كور_موديلس_تاسك_ريسبونس_خطأ` | `runapi.core.models.TaskResponse.error` | دالة |
| `رونابي_كور_موديلس_تاسك_ريسبونس_ستاتوس` | `runapi.core.models.TaskResponse.status` | دالة |
| `رونابي_كور_موديلس_تاسك_ريسبونس_وساج` | `runapi.core.models.TaskResponse.usage` | دالة |
| `رونابي_كور_موديلس_تاسك_ريسبونس_يد` | `runapi.core.models.TaskResponse.id` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة` | `runapi.core.models.TaskResult` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_خطأ` | `runapi.core.models.TaskResult.error` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_ريسبونس` | `runapi.core.models.TaskResult.response` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_ريسبونس_2` | `runapi.core.models.TaskResultResponse` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_ريسبونس_بودي` | `runapi.core.models.TaskResultResponse.body` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_ريسبونس_ستاتوس` | `runapi.core.models.TaskResultResponse.status` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_ريسبونس_كونتينت_نوع` | `runapi.core.models.TaskResultResponse.content_type` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_ريسبونس_هيديرس` | `runapi.core.models.TaskResultResponse.headers` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_ستاتوس` | `runapi.core.models.TaskResult.status` | دالة |
| `رونابي_كور_موديلس_تاسك_نتيجة_يد` | `runapi.core.models.TaskResult.id` | دالة |
| `رونابي_كور_موديلس_تاسك_وساج` | `runapi.core.models.TaskUsage` | دالة |
| `رونابي_كور_موديلس_تاسك_وساج_جينيراتيد_يماجيس` | `runapi.core.models.TaskUsage.generated_images` | دالة |
| `رونابي_كور_موديلس_تاسك_وساج_كوست` | `runapi.core.models.TaskUsage.cost` | دالة |
| `رونابي_كور_موديلس_ديناميك_موديل` | `runapi.core.models.DynamicModel` | دالة |
| `رونابي_كور_موديلس_ريكويريد` | `runapi.core.models.required` | دالة |
| `رونابي_كور_موديلس_فيلد` | `runapi.core.models.Field` | دالة |
| `رونابي_كور_موديلس_وبتيونال` | `runapi.core.models.optional` | دالة |
| `رونابي_كور_مولتيبارت_مولتيبارت_بودي` | `runapi.core.multipart.MultipartBody` | دالة |
| `رونابي_كور_مولتيبارت_مولتيبارت_ملف` | `runapi.core.multipart.MultipartFile` | دالة |
| `رونابي_كور_هتب_كلينت_هتب_كلينت` | `runapi.core.http_client.HttpClient` | دالة |
| `رونابي_كور_هتب_كلينت_هتب_كلينت_أغلق` | `runapi.core.http_client.HttpClient.close` | دالة |
| `رونابي_كور_هتب_كلينت_هتب_كلينت_ريكويست` | `runapi.core.http_client.HttpClient.request` | دالة |
| `رونابي_كور_هتب_كلينت_هتب_كلينت_ريكويست_بايتات` | `runapi.core.http_client.HttpClient.request_bytes` | دالة |
| `رونابي_كور_هتب_كلينت_هتب_كلينت_وبلود` | `runapi.core.http_client.HttpClient.upload` | دالة |
| `رونابي_كور_وبلودس_وبلود_جزء` | `runapi.core.uploads.UploadPart` | دالة |
| `رونابي_كور_وبلودس_وبلود_جزء_كريتيد_عند` | `runapi.core.uploads.UploadPart.created_at` | دالة |
| `رونابي_كور_وبلودس_وبلود_جزء_وبجيكت` | `runapi.core.uploads.UploadPart.object` | دالة |
| `رونابي_كور_وبلودس_وبلود_جزء_وبلود_يد` | `runapi.core.uploads.UploadPart.upload_id` | دالة |
| `رونابي_كور_وبلودس_وبلود_جزء_يد` | `runapi.core.uploads.UploadPart.id` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت` | `runapi.core.uploads.UploadObject` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_بايتات` | `runapi.core.uploads.UploadObject.bytes` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_بوربوس` | `runapi.core.uploads.UploadObject.purpose` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_ستاتوس` | `runapi.core.uploads.UploadObject.status` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_فيلينام` | `runapi.core.uploads.UploadObject.filename` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_كريتيد_عند` | `runapi.core.uploads.UploadObject.created_at` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_ملف` | `runapi.core.uploads.UploadObject.file` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_وبجيكت` | `runapi.core.uploads.UploadObject.object` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_يد` | `runapi.core.uploads.UploadObject.id` | دالة |
| `رونابي_كور_وبلودس_وبلود_وبجيكت_ينتهي_عند` | `runapi.core.uploads.UploadObject.expires_at` | دالة |
| `رونابي_كور_وبلودس_وبلودس` | `runapi.core.uploads.Uploads` | دالة |
| `رونابي_كور_وبلودس_وبلودس_أضف_جزء` | `runapi.core.uploads.Uploads.add_part` | دالة |
| `رونابي_كور_وبلودس_وبلودس_إنشاء` | `runapi.core.uploads.Uploads.create` | دالة |
| `رونابي_كور_وبلودس_وبلودس_كانسيل` | `runapi.core.uploads.Uploads.cancel` | دالة |
| `رونابي_كور_وبلودس_وبلودس_كومبليت` | `runapi.core.uploads.Uploads.complete` | دالة |
| `رونابي_كور_يرورس_اوثينتيكاتيون_خطأ` | `runapi.core.errors.AuthenticationError` | دالة |
| `رونابي_كور_يرورس_تاسك_فيليد_خطأ` | `runapi.core.errors.TaskFailedError` | دالة |
| `رونابي_كور_يرورس_تاسك_مهلة_خطأ` | `runapi.core.errors.TaskTimeoutError` | دالة |
| `رونابي_كور_يرورس_خطأ` | `runapi.core.errors.Error` | دالة |
| `رونابي_كور_يرورس_خطأ_إلى_قاموس` | `runapi.core.errors.Error.to_dict` | دالة |
| `رونابي_كور_يرورس_خطأ_ريسبونس_هيدير` | `runapi.core.errors.Error.response_header` | دالة |
| `رونابي_كور_يرورس_خطأ_فروم_ريسبونس` | `runapi.core.errors.error_from_response` | دالة |
| `رونابي_كور_يرورس_خطأ_فروم_ريسبونس_بيانات` | `runapi.core.errors.error_from_response_data` | دالة |
| `رونابي_كور_يرورس_سيرفير_خطأ` | `runapi.core.errors.ServerError` | دالة |
| `رونابي_كور_يرورس_سيرفيك_ونافيلابل_خطأ` | `runapi.core.errors.ServiceUnavailableError` | دالة |
| `رونابي_كور_يرورس_فاليداتيون_خطأ` | `runapi.core.errors.ValidationError` | دالة |
| `رونابي_كور_يرورس_كونفليكت_خطأ` | `runapi.core.errors.ConflictError` | دالة |
| `رونابي_كور_يرورس_معدل_حد_خطأ` | `runapi.core.errors.RateLimitError` | دالة |
| `رونابي_كور_يرورس_مهلة_خطأ` | `runapi.core.errors.TimeoutError` | دالة |
| `رونابي_كور_يرورس_نوت_فاوند_خطأ` | `runapi.core.errors.NotFoundError` | دالة |
| `رونابي_كور_يرورس_نيتورك_خطأ` | `runapi.core.errors.NetworkError` | دالة |
| `رونابي_كور_يرورس_ينسوفيسينت_كريديتس_خطأ` | `runapi.core.errors.InsufficientCreditsError` | دالة |
| `رونابي_ومنيهومان_أنواع_اوديو_إلى_فيديو_ريسبونس` | `runapi.omnihuman.types.AudioToVideoResponse` | دالة |
| `رونابي_ومنيهومان_أنواع_اوديو_إلى_فيديو_ريسبونس_خطأ` | `runapi.omnihuman.types.AudioToVideoResponse.error` | دالة |
| `رونابي_ومنيهومان_أنواع_اوديو_إلى_فيديو_ريسبونس_ستاتوس` | `runapi.omnihuman.types.AudioToVideoResponse.status` | دالة |
| `رونابي_ومنيهومان_أنواع_اوديو_إلى_فيديو_ريسبونس_فيديوس` | `runapi.omnihuman.types.AudioToVideoResponse.videos` | دالة |
| `رونابي_ومنيهومان_أنواع_اوديو_إلى_فيديو_ريسبونس_يد` | `runapi.omnihuman.types.AudioToVideoResponse.id` | دالة |
| `رونابي_ومنيهومان_أنواع_سوبجيكت_ديتيكتيون_ريسبونس` | `runapi.omnihuman.types.SubjectDetectionResponse` | دالة |
| `رونابي_ومنيهومان_أنواع_سوبجيكت_ديتيكتيون_ريسبونس_خطأ` | `runapi.omnihuman.types.SubjectDetectionResponse.error` | دالة |
| `رونابي_ومنيهومان_أنواع_سوبجيكت_ديتيكتيون_ريسبونس_ستاتوس` | `runapi.omnihuman.types.SubjectDetectionResponse.status` | دالة |
| `رونابي_ومنيهومان_أنواع_سوبجيكت_ديتيكتيون_ريسبونس_ماسكس` | `runapi.omnihuman.types.SubjectDetectionResponse.masks` | دالة |
| `رونابي_ومنيهومان_أنواع_سوبجيكت_ديتيكتيون_ريسبونس_يد` | `runapi.omnihuman.types.SubjectDetectionResponse.id` | دالة |
| `رونابي_ومنيهومان_أنواع_فيديو` | `runapi.omnihuman.types.Video` | دالة |
| `رونابي_ومنيهومان_أنواع_فيديو_ورل` | `runapi.omnihuman.types.Video.url` | دالة |
| `رونابي_ومنيهومان_أنواع_كومبليتيد_اوديو_إلى_فيديو_ريسبونس` | `runapi.omnihuman.types.CompletedAudioToVideoResponse` | دالة |
| `رونابي_ومنيهومان_أنواع_كومبليتيد_اوديو_إلى_فيديو_ريسبونس_فيديوس` | `runapi.omnihuman.types.CompletedAudioToVideoResponse.videos` | دالة |
| `رونابي_ومنيهومان_أنواع_كومبليتيد_سوبجيكت_ديتيكتيون_ريسبونس` | `runapi.omnihuman.types.CompletedSubjectDetectionResponse` | دالة |
| `رونابي_ومنيهومان_أنواع_كومبليتيد_سوبجيكت_ديتيكتيون_ريسبونس_ماسكس` | `runapi.omnihuman.types.CompletedSubjectDetectionResponse.masks` | دالة |
| `رونابي_ومنيهومان_أنواع_كومبليتيد_هومان_يدينتيفيكاتيون_ريسبونس` | `runapi.omnihuman.types.CompletedHumanIdentificationResponse` | دالة |
| `رونابي_ومنيهومان_أنواع_كومبليتيد_هومان_يدينتيفيكاتيون_ريسبونس_سوبجيكت_ستاتوس` | `runapi.omnihuman.types.CompletedHumanIdentificationResponse.subject_status` | دالة |
| `رونابي_ومنيهومان_أنواع_ماسك` | `runapi.omnihuman.types.Mask` | دالة |
| `رونابي_ومنيهومان_أنواع_ماسك_ورل` | `runapi.omnihuman.types.Mask.url` | دالة |
| `رونابي_ومنيهومان_أنواع_هومان_يدينتيفيكاتيون_ريسبونس` | `runapi.omnihuman.types.HumanIdentificationResponse` | دالة |
| `رونابي_ومنيهومان_أنواع_هومان_يدينتيفيكاتيون_ريسبونس_خطأ` | `runapi.omnihuman.types.HumanIdentificationResponse.error` | دالة |
| `رونابي_ومنيهومان_أنواع_هومان_يدينتيفيكاتيون_ريسبونس_ستاتوس` | `runapi.omnihuman.types.HumanIdentificationResponse.status` | دالة |
| `رونابي_ومنيهومان_أنواع_هومان_يدينتيفيكاتيون_ريسبونس_سوبجيكت_ستاتوس` | `runapi.omnihuman.types.HumanIdentificationResponse.subject_status` | دالة |
| `رونابي_ومنيهومان_أنواع_هومان_يدينتيفيكاتيون_ريسبونس_يد` | `runapi.omnihuman.types.HumanIdentificationResponse.id` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_اوديو_إلى_فيديو_اوديو_إلى_فيديو` | `runapi.omnihuman.resources.audio_to_video.AudioToVideo` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_اوديو_إلى_فيديو_اوديو_إلى_فيديو_إنشاء` | `runapi.omnihuman.resources.audio_to_video.AudioToVideo.create` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_اوديو_إلى_فيديو_اوديو_إلى_فيديو_جلب` | `runapi.omnihuman.resources.audio_to_video.AudioToVideo.get` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_اوديو_إلى_فيديو_اوديو_إلى_فيديو_شغّل` | `runapi.omnihuman.resources.audio_to_video.AudioToVideo.run` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_سوبجيكت_ديتيكتيون_سوبجيكت_ديتيكتيون` | `runapi.omnihuman.resources.subject_detection.SubjectDetection` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_سوبجيكت_ديتيكتيون_سوبجيكت_ديتيكتيون_إنشاء` | `runapi.omnihuman.resources.subject_detection.SubjectDetection.create` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_سوبجيكت_ديتيكتيون_سوبجيكت_ديتيكتيون_جلب` | `runapi.omnihuman.resources.subject_detection.SubjectDetection.get` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_سوبجيكت_ديتيكتيون_سوبجيكت_ديتيكتيون_شغّل` | `runapi.omnihuman.resources.subject_detection.SubjectDetection.run` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_هومان_يدينتيفيكاتيون_هومان_يدينتيفيكاتيون` | `runapi.omnihuman.resources.human_identification.HumanIdentification` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_هومان_يدينتيفيكاتيون_هومان_يدينتيفيكاتيون_إنشاء` | `runapi.omnihuman.resources.human_identification.HumanIdentification.create` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_هومان_يدينتيفيكاتيون_هومان_يدينتيفيكاتيون_جلب` | `runapi.omnihuman.resources.human_identification.HumanIdentification.get` | دالة |
| `رونابي_ومنيهومان_ريساورسيس_هومان_يدينتيفيكاتيون_هومان_يدينتيفيكاتيون_شغّل` | `runapi.omnihuman.resources.human_identification.HumanIdentification.run` | دالة |
| `رونابي_ومنيهومان_كلينت_ومنيهومان_كلينت` | `runapi.omnihuman.client.OmnihumanClient` | دالة |
| `رونابي_كور_إعداد_افتراضي_BASE_URL` | `runapi.core.config.DEFAULT_BASE_URL` | ثابت |
| `رونابي_كور_اكاونت_اكاونت_INFO_يندبوينت` | `runapi.core.account.Account.INFO_ENDPOINT` | ثابت |
| `رونابي_كور_اكاونت_اكاونت_بالانك_يندبوينت` | `runapi.core.account.Account.BALANCE_ENDPOINT` | ثابت |
| `رونابي_كور_اوث_ENV_VAR_NAME` | `runapi.core.auth.ENV_VAR_NAME` | ثابت |
| `رونابي_كور_اوث_ميسينج_KEY_ميساج` | `runapi.core.auth.MISSING_KEY_MESSAGE` | ثابت |
| `رونابي_كور_بريسينج_بريسينج_ستشيدوليس_يندبوينت` | `runapi.core.pricing.Pricing.SCHEDULES_ENDPOINT` | ثابت |
| `رونابي_كور_بريسينج_بريسينج_كوتيس_يندبوينت` | `runapi.core.pricing.Pricing.QUOTES_ENDPOINT` | ثابت |
| `رونابي_كور_فيليس_فيليس_كلينت_بروتوكول_يندبوينت` | `runapi.core.files.FilesClient.PROTOCOL_ENDPOINT` | ثابت |
| `رونابي_كور_فيليس_فيليس_كلينت_بريبار_يندبوينت` | `runapi.core.files.FilesClient.PREPARE_ENDPOINT` | ثابت |
| `رونابي_كور_فيليس_فيليس_كلينت_كونفيرم_يندبوينت` | `runapi.core.files.FilesClient.CONFIRM_ENDPOINT` | ثابت |
| `رونابي_كور_فيليس_فيليس_كلينت_يندبوينت` | `runapi.core.files.FilesClient.ENDPOINT` | ثابت |
| `رونابي_كور_كونستانتس_HTTP_ريكويست_مهلة` | `runapi.core.constants.HTTP_REQUEST_TIMEOUT` | ثابت |
| `رونابي_كور_كونستانتس_MAX_ريتريس` | `runapi.core.constants.MAX_RETRIES` | ثابت |
| `رونابي_كور_كونستانتس_RETRY_BASE_DELAY` | `runapi.core.constants.RETRY_BASE_DELAY` | ثابت |
| `رونابي_كور_كونستانتس_RETRY_MAX_DELAY` | `runapi.core.constants.RETRY_MAX_DELAY` | ثابت |
| `رونابي_كور_كونستانتس_SDK_USER_AGENT` | `runapi.core.constants.SDK_USER_AGENT` | ثابت |
| `رونابي_كور_كونستانتس_افتراضي_BASE_URL` | `runapi.core.constants.DEFAULT_BASE_URL` | ثابت |
| `رونابي_كور_كونستانتس_بولينج_MAX_WAIT` | `runapi.core.constants.POLLING_MAX_WAIT` | ثابت |
| `رونابي_كور_كونستانتس_بولينج_ينتيرفال` | `runapi.core.constants.POLLING_INTERVAL` | ثابت |
| `رونابي_كور_وبلودس_وبلودس_يندبوينت` | `runapi.core.uploads.Uploads.ENDPOINT` | ثابت |
| `رونابي_ومنيهومان_ريساورسيس_اوديو_إلى_فيديو_اوديو_إلى_فيديو_يندبوينت` | `runapi.omnihuman.resources.audio_to_video.AudioToVideo.ENDPOINT` | ثابت |
| `رونابي_ومنيهومان_ريساورسيس_سوبجيكت_ديتيكتيون_سوبجيكت_ديتيكتيون_يندبوينت` | `runapi.omnihuman.resources.subject_detection.SubjectDetection.ENDPOINT` | ثابت |
| `رونابي_ومنيهومان_ريساورسيس_هومان_يدينتيفيكاتيون_هومان_يدينتيفيكاتيون_يندبوينت` | `runapi.omnihuman.resources.human_identification.HumanIdentification.ENDPOINT` | ثابت |
