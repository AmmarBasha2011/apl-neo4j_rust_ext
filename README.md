Last updated: 2026-12-05

# مكتبة neo4j_rust_ext للغة APL

مكتبة neo4j للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `neo4j`.

## التثبيت

```
عمار مكتبة تحميل neo4j_rust_ext
```

أو من داخل مشروعك:

```apl
استورد neo4j
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `neo4j`، فلازم تكون متسطبة:

```
pip install neo4j-rust-ext
```

## الكلمات اللي بتضيفها

**189 عنصراً عربياً** (الدوال: 158، الثوابت: 31).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `نيو_4_ج_ابي_اسينك_بوكمارك_ماناجير` | `neo4j.api.AsyncBookmarkManager` | دالة |
| `نيو_4_ج_ابي_اسينك_بوكمارك_ماناجير_جلب_بوكماركس` | `neo4j.api.AsyncBookmarkManager.get_bookmarks` | دالة |
| `نيو_4_ج_ابي_اسينك_بوكمارك_ماناجير_حدّث_بوكماركس` | `neo4j.api.AsyncBookmarkManager.update_bookmarks` | دالة |
| `نيو_4_ج_ابي_اوث` | `neo4j.api.Auth` | دالة |
| `نيو_4_ج_ابي_باسيك_اوث` | `neo4j.api.basic_auth` | دالة |
| `نيو_4_ج_ابي_بوكمارك_ماناجير` | `neo4j.api.BookmarkManager` | دالة |
| `نيو_4_ج_ابي_بوكمارك_ماناجير_جلب_بوكماركس` | `neo4j.api.BookmarkManager.get_bookmarks` | دالة |
| `نيو_4_ج_ابي_بوكمارك_ماناجير_حدّث_بوكماركس` | `neo4j.api.BookmarkManager.update_bookmarks` | دالة |
| `نيو_4_ج_ابي_بوكماركس` | `neo4j.api.Bookmarks` | دالة |
| `نيو_4_ج_ابي_بوكماركس_فروم_راو_قيم` | `neo4j.api.Bookmarks.from_raw_values` | دالة |
| `نيو_4_ج_ابي_بيرير_اوث` | `neo4j.api.bearer_auth` | دالة |
| `نيو_4_ج_ابي_سيرفير_معلومات` | `neo4j.api.ServerInfo` | دالة |
| `نيو_4_ج_ابي_سيرفير_معلومات_حدّث` | `neo4j.api.ServerInfo.update` | دالة |
| `نيو_4_ج_ابي_كوستوم_اوث` | `neo4j.api.custom_auth` | دالة |
| `نيو_4_ج_ابي_كيربيروس_اوث` | `neo4j.api.kerberos_auth` | دالة |
| `نيو_4_ج_جراف_جراف` | `neo4j.graph.Graph` | دالة |
| `نيو_4_ج_جراف_جراف_ريلاتيونشيب_نوع` | `neo4j.graph.Graph.relationship_type` | دالة |
| `نيو_4_ج_جراف_ريلاتيونشيب` | `neo4j.graph.Relationship` | دالة |
| `نيو_4_ج_جراف_مسار` | `neo4j.graph.Path` | دالة |
| `نيو_4_ج_جراف_نود` | `neo4j.graph.Node` | دالة |
| `نيو_4_ج_جراف_ينتيتي` | `neo4j.graph.Entity` | دالة |
| `نيو_4_ج_جراف_ينتيتي_جلب` | `neo4j.graph.Entity.get` | دالة |
| `نيو_4_ج_جراف_ينتيتي_ضبط_عرض` | `neo4j.graph.EntitySetView` | دالة |
| `نيو_4_ج_جراف_ينتيتي_عناصر` | `neo4j.graph.Entity.items` | دالة |
| `نيو_4_ج_جراف_ينتيتي_قيم` | `neo4j.graph.Entity.values` | دالة |
| `نيو_4_ج_جراف_ينتيتي_مفاتيح` | `neo4j.graph.Entity.keys` | دالة |
| `نيو_4_ج_ديبوج_واتش` | `neo4j.debug.watch` | دالة |
| `نيو_4_ج_ديبوج_واتشير` | `neo4j.debug.Watcher` | دالة |
| `نيو_4_ج_ديبوج_واتشير_إيقاف` | `neo4j.debug.Watcher.stop` | دالة |
| `نيو_4_ج_ديبوج_واتشير_واتش` | `neo4j.debug.Watcher.watch` | دالة |
| `نيو_4_ج_سباتيال_WGS_84_بوينت` | `neo4j.spatial.WGS84Point` | دالة |
| `نيو_4_ج_سباتيال_بوينت` | `neo4j.spatial.Point` | دالة |
| `نيو_4_ج_سباتيال_كارتيسيان_بوينت` | `neo4j.spatial.CartesianPoint` | دالة |
| `نيو_4_ج_فيكتور_فيكتور` | `neo4j.vector.Vector` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_D_نوع` | `neo4j.vector.VectorDType` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_إلى_بيارو` | `neo4j.vector.Vector.to_pyarrow` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_إلى_ناتيف` | `neo4j.vector.Vector.to_native` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_إلى_نومبي` | `neo4j.vector.Vector.to_numpy` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_راو` | `neo4j.vector.Vector.raw` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_ضبط_راو` | `neo4j.vector.Vector.set_raw` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_فروم_بايتات` | `neo4j.vector.Vector.from_bytes` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_فروم_بيارو` | `neo4j.vector.Vector.from_pyarrow` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_فروم_ناتيف` | `neo4j.vector.Vector.from_native` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_فروم_نومبي` | `neo4j.vector.Vector.from_numpy` | دالة |
| `نيو_4_ج_فيكتور_فيكتور_ينديان` | `neo4j.vector.VectorEndian` | دالة |
| `نيو_4_ج_وارنينجس_بريفيو_وارنينج` | `neo4j.warnings.PreviewWarning` | دالة |
| `نيو_4_ج_وارنينجس_نيو_4_ج_ديبريكاتيون_وارنينج` | `neo4j.warnings.Neo4jDeprecationWarning` | دالة |
| `نيو_4_ج_وارنينجس_نيو_4_ج_وارنينج` | `neo4j.warnings.Neo4jWarning` | دالة |
| `نيو_4_ج_وقت_تاريخ` | `neo4j.time.Date` | دالة |
| `نيو_4_ج_وقت_تاريخ_أيام_ين_سنة` | `neo4j.time.Date.days_in_year` | دالة |
| `نيو_4_ج_وقت_تاريخ_أيام_ين_شهر` | `neo4j.time.Date.days_in_month` | دالة |
| `نيو_4_ج_وقت_تاريخ_إلى_ترتيبي` | `neo4j.time.Date.to_ordinal` | دالة |
| `نيو_4_ج_وقت_تاريخ_إلى_كلوك_وقت` | `neo4j.time.Date.to_clock_time` | دالة |
| `نيو_4_ج_وقت_تاريخ_إلى_ناتيف` | `neo4j.time.Date.to_native` | دالة |
| `نيو_4_ج_وقت_تاريخ_بارس` | `neo4j.time.Date.parse` | دالة |
| `نيو_4_ج_وقت_تاريخ_تودي` | `neo4j.time.Date.today` | دالة |
| `نيو_4_ج_وقت_تاريخ_ريبلاك` | `neo4j.time.Date.replace` | دالة |
| `نيو_4_ج_وقت_تاريخ_فروم_ترتيبي` | `neo4j.time.Date.from_ordinal` | دالة |
| `نيو_4_ج_وقت_تاريخ_فروم_تيميستامب` | `neo4j.time.Date.from_timestamp` | دالة |
| `نيو_4_ج_وقت_تاريخ_فروم_كلوك_وقت` | `neo4j.time.Date.from_clock_time` | دالة |
| `نيو_4_ج_وقت_تاريخ_فروم_ناتيف` | `neo4j.time.Date.from_native` | دالة |
| `نيو_4_ج_وقت_تاريخ_فروم_يسو_فورمات` | `neo4j.time.Date.from_iso_format` | دالة |
| `نيو_4_ج_وقت_تاريخ_هل_ليب_سنة` | `neo4j.time.Date.is_leap_year` | دالة |
| `نيو_4_ج_وقت_تاريخ_وتك_تودي` | `neo4j.time.Date.utc_today` | دالة |
| `نيو_4_ج_وقت_تاريخ_وتك_فروم_تيميستامب` | `neo4j.time.Date.utc_from_timestamp` | دالة |
| `نيو_4_ج_وقت_تاريخ_وقت_صف` | `neo4j.time.Date.time_tuple` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت` | `neo4j.time.DateTime` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_إلى_ترتيبي` | `neo4j.time.DateTime.to_ordinal` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_إلى_كلوك_وقت` | `neo4j.time.DateTime.to_clock_time` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_إلى_ناتيف` | `neo4j.time.DateTime.to_native` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_اس_تيميزون` | `neo4j.time.DateTime.as_timezone` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_بارس` | `neo4j.time.DateTime.parse` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_تاريخ` | `neo4j.time.DateTime.date` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_تزنام` | `neo4j.time.DateTime.tzname` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_تيميتز` | `neo4j.time.DateTime.timetz` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_دست` | `neo4j.time.DateTime.dst` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_ريبلاك` | `neo4j.time.DateTime.replace` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_فروم_ترتيبي` | `neo4j.time.DateTime.from_ordinal` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_فروم_تيميستامب` | `neo4j.time.DateTime.from_timestamp` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_فروم_كلوك_وقت` | `neo4j.time.DateTime.from_clock_time` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_فروم_ناتيف` | `neo4j.time.DateTime.from_native` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_فروم_يسو_فورمات` | `neo4j.time.DateTime.from_iso_format` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_كومبين` | `neo4j.time.DateTime.combine` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_نو` | `neo4j.time.DateTime.now` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_وتك_فروم_تيميستامب` | `neo4j.time.DateTime.utc_from_timestamp` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_وتك_نو` | `neo4j.time.DateTime.utc_now` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_وتك_وفسيت` | `neo4j.time.DateTime.utc_offset` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_وتك_وقت_صف` | `neo4j.time.DateTime.utc_time_tuple` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_وقت` | `neo4j.time.DateTime.time` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_وقت_صف` | `neo4j.time.DateTime.time_tuple` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_ويكدي` | `neo4j.time.DateTime.weekday` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_يسو_فورمات` | `neo4j.time.DateTime.iso_format` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_يسو_كاليندار` | `neo4j.time.DateTime.iso_calendar` | دالة |
| `نيو_4_ج_وقت_تاريخ_ووقت_يسو_ويكدي` | `neo4j.time.DateTime.iso_weekday` | دالة |
| `نيو_4_ج_وقت_تاريخ_ويكدي` | `neo4j.time.Date.weekday` | دالة |
| `نيو_4_ج_وقت_تاريخ_يسو_فورمات` | `neo4j.time.Date.iso_format` | دالة |
| `نيو_4_ج_وقت_تاريخ_يسو_كاليندار` | `neo4j.time.Date.iso_calendar` | دالة |
| `نيو_4_ج_وقت_تاريخ_يسو_ويكدي` | `neo4j.time.Date.iso_weekday` | دالة |
| `نيو_4_ج_وقت_دوراتيون` | `neo4j.time.Duration` | دالة |
| `نيو_4_ج_وقت_دوراتيون_فروم_يسو_فورمات` | `neo4j.time.Duration.from_iso_format` | دالة |
| `نيو_4_ج_وقت_دوراتيون_فروميسوفورمات` | `neo4j.time.Duration.fromisoformat` | دالة |
| `نيو_4_ج_وقت_دوراتيون_يسو_فورمات` | `neo4j.time.Duration.iso_format` | دالة |
| `نيو_4_ج_وقت_وقت` | `neo4j.time.Time` | دالة |
| `نيو_4_ج_وقت_وقت_إلى_كلوك_وقت` | `neo4j.time.Time.to_clock_time` | دالة |
| `نيو_4_ج_وقت_وقت_إلى_ناتيف` | `neo4j.time.Time.to_native` | دالة |
| `نيو_4_ج_وقت_وقت_تزنام` | `neo4j.time.Time.tzname` | دالة |
| `نيو_4_ج_وقت_وقت_دست` | `neo4j.time.Time.dst` | دالة |
| `نيو_4_ج_وقت_وقت_ريبلاك` | `neo4j.time.Time.replace` | دالة |
| `نيو_4_ج_وقت_وقت_فروم_تيكس` | `neo4j.time.Time.from_ticks` | دالة |
| `نيو_4_ج_وقت_وقت_فروم_كلوك_وقت` | `neo4j.time.Time.from_clock_time` | دالة |
| `نيو_4_ج_وقت_وقت_فروم_ناتيف` | `neo4j.time.Time.from_native` | دالة |
| `نيو_4_ج_وقت_وقت_فروم_يسو_فورمات` | `neo4j.time.Time.from_iso_format` | دالة |
| `نيو_4_ج_وقت_وقت_نو` | `neo4j.time.Time.now` | دالة |
| `نيو_4_ج_وقت_وقت_وتك_نو` | `neo4j.time.Time.utc_now` | دالة |
| `نيو_4_ج_وقت_وقت_وتك_وفسيت` | `neo4j.time.Time.utc_offset` | دالة |
| `نيو_4_ج_وقت_وقت_يسو_فورمات` | `neo4j.time.Time.iso_format` | دالة |
| `نيو_4_ج_يكسيبتيونس_اقرأ_سيرفيك_ونافيلابل` | `neo4j.exceptions.ReadServiceUnavailable` | دالة |
| `نيو_4_ج_يكسيبتيونس_اكتب_سيرفيك_ونافيلابل` | `neo4j.exceptions.WriteServiceUnavailable` | دالة |
| `نيو_4_ج_يكسيبتيونس_اوث_خطأ` | `neo4j.exceptions.AuthError` | دالة |
| `نيو_4_ج_يكسيبتيونس_اوث_كونفيجوراتيون_خطأ` | `neo4j.exceptions.AuthConfigurationError` | دالة |
| `نيو_4_ج_يكسيبتيونس_بروكين_ريكورد_خطأ` | `neo4j.exceptions.BrokenRecordError` | دالة |
| `نيو_4_ج_يكسيبتيونس_ترانساكتيون_خطأ` | `neo4j.exceptions.TransactionError` | دالة |
| `نيو_4_ج_يكسيبتيونس_ترانساكتيون_نيستينج_خطأ` | `neo4j.exceptions.TransactionNestingError` | دالة |
| `نيو_4_ج_يكسيبتيونس_ترانسينت_خطأ` | `neo4j.exceptions.TransientError` | دالة |
| `نيو_4_ج_يكسيبتيونس_توكين_منتهي` | `neo4j.exceptions.TokenExpired` | دالة |
| `نيو_4_ج_يكسيبتيونس_جقل_خطأ` | `neo4j.exceptions.GqlError` | دالة |
| `نيو_4_ج_يكسيبتيونس_جقل_خطأ_جد_حسب_جقل_ستاتوس` | `neo4j.exceptions.GqlError.find_by_gql_status` | دالة |
| `نيو_4_ج_يكسيبتيونس_جقل_خطأ_كلاسيفيكاتيون` | `neo4j.exceptions.GqlErrorClassification` | دالة |
| `نيو_4_ج_يكسيبتيونس_داتاباس_خطأ` | `neo4j.exceptions.DatabaseError` | دالة |
| `نيو_4_ج_يكسيبتيونس_داتاباس_ونافيلابل` | `neo4j.exceptions.DatabaseUnavailable` | دالة |
| `نيو_4_ج_يكسيبتيونس_دريفير_خطأ` | `neo4j.exceptions.DriverError` | دالة |
| `نيو_4_ج_يكسيبتيونس_دريفير_خطأ_هل_ريتريابل` | `neo4j.exceptions.DriverError.is_retryable` | دالة |
| `نيو_4_ج_يكسيبتيونس_راوتينج_سيرفيك_ونافيلابل` | `neo4j.exceptions.RoutingServiceUnavailable` | دالة |
| `نيو_4_ج_يكسيبتيونس_سيرتيفيكات_كونفيجوراتيون_خطأ` | `neo4j.exceptions.CertificateConfigurationError` | دالة |
| `نيو_4_ج_يكسيبتيونس_سيرفيك_ونافيلابل` | `neo4j.exceptions.ServiceUnavailable` | دالة |
| `نيو_4_ج_يكسيبتيونس_سيرفيك_ونافيلابل_هل_ريتريابل` | `neo4j.exceptions.ServiceUnavailable.is_retryable` | دالة |
| `نيو_4_ج_يكسيبتيونس_سيسيون_خطأ` | `neo4j.exceptions.SessionError` | دالة |
| `نيو_4_ج_يكسيبتيونس_سيسيون_منتهي` | `neo4j.exceptions.SessionExpired` | دالة |
| `نيو_4_ج_يكسيبتيونس_سيسيون_منتهي_هل_ريتريابل` | `neo4j.exceptions.SessionExpired.is_retryable` | دالة |
| `نيو_4_ج_يكسيبتيونس_سيفير_سينتاكس_خطأ` | `neo4j.exceptions.CypherSyntaxError` | دالة |
| `نيو_4_ج_يكسيبتيونس_سيفير_نوع_خطأ` | `neo4j.exceptions.CypherTypeError` | دالة |
| `نيو_4_ج_يكسيبتيونس_فوربيدين` | `neo4j.exceptions.Forbidden` | دالة |
| `نيو_4_ج_يكسيبتيونس_فوربيدين_عند_اقرأ_فقط_داتاباس` | `neo4j.exceptions.ForbiddenOnReadOnlyDatabase` | دالة |
| `نيو_4_ج_يكسيبتيونس_كلينت_خطأ` | `neo4j.exceptions.ClientError` | دالة |
| `نيو_4_ج_يكسيبتيونس_كونسترينت_خطأ` | `neo4j.exceptions.ConstraintError` | دالة |
| `نيو_4_ج_يكسيبتيونس_كونفيجوراتيون_خطأ` | `neo4j.exceptions.ConfigurationError` | دالة |
| `نيو_4_ج_يكسيبتيونس_كونيكتيون_اكويسيتيون_مهلة_خطأ` | `neo4j.exceptions.ConnectionAcquisitionTimeoutError` | دالة |
| `نيو_4_ج_يكسيبتيونس_كونيكتيون_بول_خطأ` | `neo4j.exceptions.ConnectionPoolError` | دالة |
| `نيو_4_ج_يكسيبتيونس_نتيجة_خطأ` | `neo4j.exceptions.ResultError` | دالة |
| `نيو_4_ج_يكسيبتيونس_نتيجة_فيليد_خطأ` | `neo4j.exceptions.ResultFailedError` | دالة |
| `نيو_4_ج_يكسيبتيونس_نتيجة_كونسوميد_خطأ` | `neo4j.exceptions.ResultConsumedError` | دالة |
| `نيو_4_ج_يكسيبتيونس_نتيجة_نوت_سينجل_خطأ` | `neo4j.exceptions.ResultNotSingleError` | دالة |
| `نيو_4_ج_يكسيبتيونس_نوت_A_ليدير` | `neo4j.exceptions.NotALeader` | دالة |
| `نيو_4_ج_يكسيبتيونس_نيو_4_ج_خطأ` | `neo4j.exceptions.Neo4jError` | دالة |
| `نيو_4_ج_يكسيبتيونس_نيو_4_ج_خطأ_هل_ريتريابل` | `neo4j.exceptions.Neo4jError.is_retryable` | دالة |
| `نيو_4_ج_يكسيبتيونس_ونسوبورتيد_سيرفير_ضرب` | `neo4j.exceptions.UnsupportedServerProduct` | دالة |
| `نيو_4_ج_يكسيبتيونس_ينكومبليت_كوميت` | `neo4j.exceptions.IncompleteCommit` | دالة |
| `نيو_4_ج_يكسيبتيونس_ينكومبليت_كوميت_هل_ريتريابل` | `neo4j.exceptions.IncompleteCommit.is_retryable` | دالة |
| `نيو_4_ج_READ_اكسيس` | `neo4j.READ_ACCESS` | ثابت |
| `نيو_4_ج_WRITE_اكسيس` | `neo4j.WRITE_ACCESS` | ثابت |
| `نيو_4_ج_ابي_READ_اكسيس` | `neo4j.api.READ_ACCESS` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_BOLT` | `neo4j.api.URI_SCHEME_BOLT` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_BOLT_SELF_سيجنيد_سيرتيفيكات` | `neo4j.api.URI_SCHEME_BOLT_SELF_SIGNED_CERTIFICATE` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_BOLT_راوتينج` | `neo4j.api.URI_SCHEME_BOLT_ROUTING` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_BOLT_سيكور` | `neo4j.api.URI_SCHEME_BOLT_SECURE` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_HTTP` | `neo4j.api.URI_SCHEME_HTTP` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_HTTPS` | `neo4j.api.URI_SCHEME_HTTPS` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_NEO4J` | `neo4j.api.URI_SCHEME_NEO4J` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_NEO4J_SELF_سيجنيد_سيرتيفيكات` | `neo4j.api.URI_SCHEME_NEO4J_SELF_SIGNED_CERTIFICATE` | ثابت |
| `نيو_4_ج_ابي_URI_ستشيم_NEO4J_سيكور` | `neo4j.api.URI_SCHEME_NEO4J_SECURE` | ثابت |
| `نيو_4_ج_ابي_WRITE_اكسيس` | `neo4j.api.WRITE_ACCESS` | ثابت |
| `نيو_4_ج_ابي_سيستيم_داتاباس` | `neo4j.api.SYSTEM_DATABASE` | ثابت |
| `نيو_4_ج_سيستيم_داتاباس` | `neo4j.SYSTEM_DATABASE` | ثابت |
| `نيو_4_ج_فيكتور_فيكتور_D_نوع_F32` | `neo4j.vector.VectorDType.F32` | ثابت |
| `نيو_4_ج_فيكتور_فيكتور_D_نوع_F64` | `neo4j.vector.VectorDType.F64` | ثابت |
| `نيو_4_ج_فيكتور_فيكتور_D_نوع_I16` | `neo4j.vector.VectorDType.I16` | ثابت |
| `نيو_4_ج_فيكتور_فيكتور_D_نوع_I32` | `neo4j.vector.VectorDType.I32` | ثابت |
| `نيو_4_ج_فيكتور_فيكتور_D_نوع_I64` | `neo4j.vector.VectorDType.I64` | ثابت |
| `نيو_4_ج_فيكتور_فيكتور_D_نوع_I8` | `neo4j.vector.VectorDType.I8` | ثابت |
| `نيو_4_ج_فيكتور_فيكتور_ينديان_BIG` | `neo4j.vector.VectorEndian.BIG` | ثابت |
| `نيو_4_ج_فيكتور_فيكتور_ينديان_ليتل` | `neo4j.vector.VectorEndian.LITTLE` | ثابت |
| `نيو_4_ج_وقت_MAX_INT64` | `neo4j.time.MAX_INT64` | ثابت |
| `نيو_4_ج_وقت_MAX_YEAR` | `neo4j.time.MAX_YEAR` | ثابت |
| `نيو_4_ج_وقت_MIN_INT64` | `neo4j.time.MIN_INT64` | ثابت |
| `نيو_4_ج_وقت_MIN_YEAR` | `neo4j.time.MIN_YEAR` | ثابت |
| `نيو_4_ج_يكسيبتيونس_جقل_خطأ_كلاسيفيكاتيون_ترانسينت_ERROR` | `neo4j.exceptions.GqlErrorClassification.TRANSIENT_ERROR` | ثابت |
| `نيو_4_ج_يكسيبتيونس_جقل_خطأ_كلاسيفيكاتيون_داتاباس_ERROR` | `neo4j.exceptions.GqlErrorClassification.DATABASE_ERROR` | ثابت |
| `نيو_4_ج_يكسيبتيونس_جقل_خطأ_كلاسيفيكاتيون_كلينت_ERROR` | `neo4j.exceptions.GqlErrorClassification.CLIENT_ERROR` | ثابت |
| `نيو_4_ج_يكسيبتيونس_جقل_خطأ_كلاسيفيكاتيون_ونكنون` | `neo4j.exceptions.GqlErrorClassification.UNKNOWN` | ثابت |
