Last updated: 2026-12-08

# مكتبة clawwall للغة APL

مكتبة clawguard للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `clawguard`.

## التثبيت

```
عمار مكتبة تحميل clawwall
```

أو من داخل مشروعك:

```apl
استورد clawguard
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `clawguard`، فلازم تكون متسطبة:

```
pip install clawwall
```

## الكلمات اللي بتضيفها

**107 عنصراً عربياً** (الدوال: 90، الثوابت: 17).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كلاوجوارد_إعداد_جلب_سيتينجس` | `clawguard.config.get_settings` | دالة |
| `كلاوجوارد_إعداد_سيتينجس` | `clawguard.config.Settings` | دالة |
| `كلاوجوارد_اب_إنشاء_اب` | `clawguard.app.create_app` | دالة |
| `كلاوجوارد_ابي_اوديت_كويري_اوديت` | `clawguard.api.audit.query_audit` | دالة |
| `كلاوجوارد_ابي_بوليسي_حدّث_بوليسي` | `clawguard.api.policy.update_policy` | دالة |
| `كلاوجوارد_ابي_بوليسي_ريلود_بوليسي` | `clawguard.api.policy.reload_policy` | دالة |
| `كلاوجوارد_ابي_داشبورد_ابي_داشبورد_إحصاءات` | `clawguard.api.dashboard_api.dashboard_stats` | دالة |
| `كلاوجوارد_ابي_داشبورد_ابي_داشبورد_باتيرنس` | `clawguard.api.dashboard_api.dashboard_patterns` | دالة |
| `كلاوجوارد_ابي_داشبورد_ابي_داشبورد_بوليسي` | `clawguard.api.dashboard_api.dashboard_policy` | دالة |
| `كلاوجوارد_ابي_سكان_سكان_كونتينت` | `clawguard.api.scan.scan_content` | دالة |
| `كلاوجوارد_ابي_هيلث_هيلث_تشيك` | `clawguard.api.health.health_check` | دالة |
| `كلاوجوارد_داشبورد_داشبورد` | `clawguard.dashboard.dashboard` | دالة |
| `كلاوجوارد_دب_اوديت_ريبوسيتوري_SQL_التشيمي_اوديت_ريبوسيتوري` | `clawguard.db.audit_repository.SQLAlchemyAuditRepository` | دالة |
| `كلاوجوارد_دب_اوديت_ريبوسيتوري_SQL_التشيمي_اوديت_ريبوسيتوري_جلب_إحصاءات` | `clawguard.db.audit_repository.SQLAlchemyAuditRepository.get_stats` | دالة |
| `كلاوجوارد_دب_اوديت_ريبوسيتوري_SQL_التشيمي_اوديت_ريبوسيتوري_جلب_يفينت` | `clawguard.db.audit_repository.SQLAlchemyAuditRepository.get_event` | دالة |
| `كلاوجوارد_دب_اوديت_ريبوسيتوري_SQL_التشيمي_اوديت_ريبوسيتوري_سجل_سكان` | `clawguard.db.audit_repository.SQLAlchemyAuditRepository.log_scan` | دالة |
| `كلاوجوارد_دب_اوديت_ريبوسيتوري_SQL_التشيمي_اوديت_ريبوسيتوري_كويري_يفينتس` | `clawguard.db.audit_repository.SQLAlchemyAuditRepository.query_events` | دالة |
| `كلاوجوارد_دب_ريبوسيتوري_اوديت_ريبوسيتوري` | `clawguard.db.repository.AuditRepository` | دالة |
| `كلاوجوارد_دب_ريبوسيتوري_اوديت_ريبوسيتوري_جلب_إحصاءات` | `clawguard.db.repository.AuditRepository.get_stats` | دالة |
| `كلاوجوارد_دب_ريبوسيتوري_اوديت_ريبوسيتوري_جلب_يفينت` | `clawguard.db.repository.AuditRepository.get_event` | دالة |
| `كلاوجوارد_دب_ريبوسيتوري_اوديت_ريبوسيتوري_سجل_سكان` | `clawguard.db.repository.AuditRepository.log_scan` | دالة |
| `كلاوجوارد_دب_ريبوسيتوري_اوديت_ريبوسيتوري_كويري_يفينتس` | `clawguard.db.repository.AuditRepository.query_events` | دالة |
| `كلاوجوارد_دب_سيسيون_أغلق_دب` | `clawguard.db.session.close_db` | دالة |
| `كلاوجوارد_دب_سيسيون_جلب_سيسيون_فاكتوري` | `clawguard.db.session.get_session_factory` | دالة |
| `كلاوجوارد_دب_سيسيون_جلب_ينجين` | `clawguard.db.session.get_engine` | دالة |
| `كلاوجوارد_دب_سيسيون_ريسيت_جلوبالس` | `clawguard.db.session.reset_globals` | دالة |
| `كلاوجوارد_دب_سيسيون_ينيت_دب` | `clawguard.db.session.init_db` | دالة |
| `كلاوجوارد_دب_موديلس_أساس` | `clawguard.db.models.Base` | دالة |
| `كلاوجوارد_دب_موديلس_سكان_يفينت` | `clawguard.db.models.ScanEvent` | دالة |
| `كلاوجوارد_دب_موديلس_فيندينج_ريكورد` | `clawguard.db.models.FindingRecord` | دالة |
| `كلاوجوارد_ديبيندينسيس_جلب_كونتينير` | `clawguard.dependencies.get_container` | دالة |
| `كلاوجوارد_ديبيندينسيس_سيرفيك_كونتينير` | `clawguard.dependencies.ServiceContainer` | دالة |
| `كلاوجوارد_ديبيندينسيس_ينيت_كونتينير` | `clawguard.dependencies.init_container` | دالة |
| `كلاوجوارد_سكانيرس_أساس_أساس_سكانير` | `clawguard.scanners.base.BaseScanner` | دالة |
| `كلاوجوارد_سكانيرس_أساس_أساس_سكانير_سكان` | `clawguard.scanners.base.BaseScanner.scan` | دالة |
| `كلاوجوارد_سكانيرس_أساس_فيندينج` | `clawguard.scanners.base.Finding` | دالة |
| `كلاوجوارد_سكانيرس_باتيرنس_بي_PII_باتيرن` | `clawguard.scanners.patterns.pii.PIIPattern` | دالة |
| `كلاوجوارد_سكانيرس_باتيرنس_سيكريتس_سيكريت_باتيرن` | `clawguard.scanners.patterns.secrets.SecretPattern` | دالة |
| `كلاوجوارد_سكانيرس_بي_سكانير_PII_سكانير` | `clawguard.scanners.pii_scanner.PIIScanner` | دالة |
| `كلاوجوارد_سكانيرس_بي_سكانير_PII_سكانير_سكان` | `clawguard.scanners.pii_scanner.PIIScanner.scan` | دالة |
| `كلاوجوارد_سكانيرس_ريجيستري_إنشاء_افتراضي_ريجيستري` | `clawguard.scanners.registry.create_default_registry` | دالة |
| `كلاوجوارد_سكانيرس_ريجيستري_سكانير_ريجيستري` | `clawguard.scanners.registry.ScannerRegistry` | دالة |
| `كلاوجوارد_سكانيرس_ريجيستري_سكانير_ريجيستري_جلب` | `clawguard.scanners.registry.ScannerRegistry.get` | دالة |
| `كلاوجوارد_سكانيرس_ريجيستري_سكانير_ريجيستري_ريجيستير` | `clawguard.scanners.registry.ScannerRegistry.register` | دالة |
| `كلاوجوارد_سكانيرس_ريجيستري_سكانير_ريجيستري_سكان_كل` | `clawguard.scanners.registry.ScannerRegistry.scan_all` | دالة |
| `كلاوجوارد_سكانيرس_سيكريت_سكانير_سيكريت_سكانير` | `clawguard.scanners.secret_scanner.SecretScanner` | دالة |
| `كلاوجوارد_سكانيرس_سيكريت_سكانير_سيكريت_سكانير_سكان` | `clawguard.scanners.secret_scanner.SecretScanner.scan` | دالة |
| `كلاوجوارد_سكانيرس_كوستوم_سكانير_كوستوم_باتيرن` | `clawguard.scanners.custom_scanner.CustomPattern` | دالة |
| `كلاوجوارد_سكانيرس_كوستوم_سكانير_كوستوم_سكانير` | `clawguard.scanners.custom_scanner.CustomScanner` | دالة |
| `كلاوجوارد_سكانيرس_كوستوم_سكانير_كوستوم_سكانير_حمّل_باتيرنس` | `clawguard.scanners.custom_scanner.CustomScanner.load_patterns` | دالة |
| `كلاوجوارد_سكانيرس_كوستوم_سكانير_كوستوم_سكانير_سكان` | `clawguard.scanners.custom_scanner.CustomScanner.scan` | دالة |
| `كلاوجوارد_موديلس_اوديت_اوديت_فيندينج` | `clawguard.models.audit.AuditFinding` | دالة |
| `كلاوجوارد_موديلس_اوديت_اوديت_كويري` | `clawguard.models.audit.AuditQuery` | دالة |
| `كلاوجوارد_موديلس_اوديت_اوديت_ينتري` | `clawguard.models.audit.AuditEntry` | دالة |
| `كلاوجوارد_موديلس_بوليسي_اجينت_رول` | `clawguard.models.policy.AgentRule` | دالة |
| `كلاوجوارد_موديلس_بوليسي_بوليسي_إعداد` | `clawguard.models.policy.PolicyConfig` | دالة |
| `كلاوجوارد_موديلس_بوليسي_ديستيناتيون_رول` | `clawguard.models.policy.DestinationRule` | دالة |
| `كلاوجوارد_موديلس_بوليسي_ريداكتيون_إعداد` | `clawguard.models.policy.RedactionConfig` | دالة |
| `كلاوجوارد_موديلس_بوليسي_سيفيريتي_وفيريد` | `clawguard.models.policy.SeverityOverride` | دالة |
| `كلاوجوارد_موديلس_داشبورد_اكتيون_عدد` | `clawguard.models.dashboard.ActionCount` | دالة |
| `كلاوجوارد_موديلس_داشبورد_باتيرن_كاتالوج` | `clawguard.models.dashboard.PatternCatalog` | دالة |
| `كلاوجوارد_موديلس_داشبورد_باتيرن_كاتالوج_ينتري` | `clawguard.models.dashboard.PatternCatalogEntry` | دالة |
| `كلاوجوارد_موديلس_داشبورد_توب_فيندينج_نوع` | `clawguard.models.dashboard.TopFindingType` | دالة |
| `كلاوجوارد_موديلس_داشبورد_داشبورد_إحصاءات` | `clawguard.models.dashboard.DashboardStats` | دالة |
| `كلاوجوارد_موديلس_داشبورد_سيفيريتي_عدد` | `clawguard.models.dashboard.SeverityCount` | دالة |
| `كلاوجوارد_موديلس_سكان_سكان_ريسبونس` | `clawguard.models.scan.ScanResponse` | دالة |
| `كلاوجوارد_موديلس_سكان_سكان_ريكويست` | `clawguard.models.scan.ScanRequest` | دالة |
| `كلاوجوارد_موديلس_سكان_فيندينج_ريسبونس` | `clawguard.models.scan.FindingResponse` | دالة |
| `كلاوجوارد_موديلس_ينومس_اكتيون` | `clawguard.models.enums.Action` | دالة |
| `كلاوجوارد_موديلس_ينومس_بوليسي_اكتيون` | `clawguard.models.enums.PolicyAction` | دالة |
| `كلاوجوارد_موديلس_ينومس_ريداكت_ستراتيجي` | `clawguard.models.enums.RedactStrategy` | دالة |
| `كلاوجوارد_موديلس_ينومس_سكانير_نوع` | `clawguard.models.enums.ScannerType` | دالة |
| `كلاوجوارد_موديلس_ينومس_سيفيريتي` | `clawguard.models.enums.Severity` | دالة |
| `كلاوجوارد_وتيلس_هاشينج_شا_256_شورت` | `clawguard.utils.hashing.sha256_short` | دالة |
| `كلاوجوارد_وتيلس_هاشينج_شا_256_هاش` | `clawguard.utils.hashing.sha256_hash` | دالة |
| `كلاوجوارد_وتيلس_ينتروبي_شانون_ينتروبي` | `clawguard.utils.entropy.shannon_entropy` | دالة |
| `كلاوجوارد_وتيلس_ينتروبي_هل_هيغ_ينتروبي` | `clawguard.utils.entropy.is_high_entropy` | دالة |
| `كلاوجوارد_ينجين_اكتيون_هاندلير_اكتيون_نتيجة` | `clawguard.engine.action_handler.ActionResult` | دالة |
| `كلاوجوارد_ينجين_اكتيون_هاندلير_اكتيون_هاندلير` | `clawguard.engine.action_handler.ActionHandler` | دالة |
| `كلاوجوارد_ينجين_اكتيون_هاندلير_اكتيون_هاندلير_هاندل` | `clawguard.engine.action_handler.ActionHandler.handle` | دالة |
| `كلاوجوارد_ينجين_بوليسي_ينجين_بوليسي_ديسيسيون` | `clawguard.engine.policy_engine.PolicyDecision` | دالة |
| `كلاوجوارد_ينجين_بوليسي_ينجين_بوليسي_ينجين` | `clawguard.engine.policy_engine.PolicyEngine` | دالة |
| `كلاوجوارد_ينجين_بوليسي_ينجين_بوليسي_ينجين_جلب_سكانيرس_فور_ديستيناتيون` | `clawguard.engine.policy_engine.PolicyEngine.get_scanners_for_destination` | دالة |
| `كلاوجوارد_ينجين_بوليسي_ينجين_بوليسي_ينجين_حمّل_فروم_ملف` | `clawguard.engine.policy_engine.PolicyEngine.load_from_file` | دالة |
| `كلاوجوارد_ينجين_بوليسي_ينجين_بوليسي_ينجين_ريلود` | `clawguard.engine.policy_engine.PolicyEngine.reload` | دالة |
| `كلاوجوارد_ينجين_بوليسي_ينجين_بوليسي_ينجين_ساف_إلى_ملف` | `clawguard.engine.policy_engine.PolicyEngine.save_to_file` | دالة |
| `كلاوجوارد_ينجين_بوليسي_ينجين_بوليسي_ينجين_يفالوات` | `clawguard.engine.policy_engine.PolicyEngine.evaluate` | دالة |
| `كلاوجوارد_ينجين_بوليسي_ينجين_بوليسي_ينجين_يفالوات_ويث_برومبت` | `clawguard.engine.policy_engine.PolicyEngine.evaluate_with_prompt` | دالة |
| `كلاوجوارد_ينجين_ريداكتور_ريداكتور` | `clawguard.engine.redactor.Redactor` | دالة |
| `كلاوجوارد_ينجين_ريداكتور_ريداكتور_ريداكت` | `clawguard.engine.redactor.Redactor.redact` | دالة |
| `كلاوجوارد_موديلس_ينومس_اكتيون_ALLOW` | `clawguard.models.enums.Action.ALLOW` | ثابت |
| `كلاوجوارد_موديلس_ينومس_اكتيون_BLOCK` | `clawguard.models.enums.Action.BLOCK` | ثابت |
| `كلاوجوارد_موديلس_ينومس_اكتيون_برومبت` | `clawguard.models.enums.Action.PROMPT` | ثابت |
| `كلاوجوارد_موديلس_ينومس_اكتيون_ريداكت` | `clawguard.models.enums.Action.REDACT` | ثابت |
| `كلاوجوارد_موديلس_ينومس_بوليسي_اكتيون_ALLOW` | `clawguard.models.enums.PolicyAction.ALLOW` | ثابت |
| `كلاوجوارد_موديلس_ينومس_بوليسي_اكتيون_BLOCK` | `clawguard.models.enums.PolicyAction.BLOCK` | ثابت |
| `كلاوجوارد_موديلس_ينومس_بوليسي_اكتيون_ريداكت` | `clawguard.models.enums.PolicyAction.REDACT` | ثابت |
| `كلاوجوارد_موديلس_ينومس_ريداكت_ستراتيجي_HASH` | `clawguard.models.enums.RedactStrategy.HASH` | ثابت |
| `كلاوجوارد_موديلس_ينومس_ريداكت_ستراتيجي_MASK` | `clawguard.models.enums.RedactStrategy.MASK` | ثابت |
| `كلاوجوارد_موديلس_ينومس_ريداكت_ستراتيجي_احذف` | `clawguard.models.enums.RedactStrategy.REMOVE` | ثابت |
| `كلاوجوارد_موديلس_ينومس_سكانير_نوع_PII` | `clawguard.models.enums.ScannerType.PII` | ثابت |
| `كلاوجوارد_موديلس_ينومس_سكانير_نوع_سيكريت` | `clawguard.models.enums.ScannerType.SECRET` | ثابت |
| `كلاوجوارد_موديلس_ينومس_سكانير_نوع_كوستوم` | `clawguard.models.enums.ScannerType.CUSTOM` | ثابت |
| `كلاوجوارد_موديلس_ينومس_سيفيريتي_HIGH` | `clawguard.models.enums.Severity.HIGH` | ثابت |
| `كلاوجوارد_موديلس_ينومس_سيفيريتي_LOW` | `clawguard.models.enums.Severity.LOW` | ثابت |
| `كلاوجوارد_موديلس_ينومس_سيفيريتي_كريتيكال` | `clawguard.models.enums.Severity.CRITICAL` | ثابت |
| `كلاوجوارد_موديلس_ينومس_سيفيريتي_ميديوم` | `clawguard.models.enums.Severity.MEDIUM` | ثابت |
