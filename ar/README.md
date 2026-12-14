# الملخصات العربية

ملخصات سريعة للغات البرمجة والرموز المستخدمة يومياً.

[→ English](../README.md) · [فهرس المجلد الإنجليزي](../en/README.md) · [الفهرس العربي الرئيسي](../README.ar.md)

## لغات الأنظمة والأداء

| الملف | المحتوى |
|---|---|
| [c.md](c.md) | C17: الأنواع، المؤشرات، الذاكرة (`malloc/free`)، النصوص، structs، الملفات، gcc/ASan/gdb |
| [cpp.md](cpp.md) | C++20: RAII، المؤشرات الذكية، الحاويات، الخوارزميات، اللامبدا، القوالب/concepts، ranges، الخيوط |
| [rust.md](rust.md) | Rust: الملكية والاستعارة (Ownership/Borrowing)، Lifetimes، Option/Result، Traits، Cargo، التزامن |
| [go.md](go.md) | Go: الشرائح والخرائط، الواجهات، الأخطاء، التزامن (goroutines/channels)، الاختبارات |
| [assembly-x86-64.md](assembly-x86-64.md) | Assembly x86-64: السجلات، التعليمات، SysV ABI، syscalls، Intel مقابل AT&T، أدوات التحليل |

## الويب وقواعد البيانات

| الملف | المحتوى |
|---|---|
| [javascript.md](javascript.md) | JavaScript ES2023+: الأنواع، المصفوفات، الكائنات، الأصناف، Promises/async، DOM |
| [typescript.md](typescript.md) | TypeScript 5: الأنواع، الواجهات، Generics، Utility Types، التضييق، tsconfig |
| [php.md](php.md) | PHP 8.2+: الأنواع، المصفوفات، الأصناف، الأخطاء، PDO/Prepared Statements، Composer |
| [sql.md](sql.md) | SQL (PostgreSQL/MySQL): SELECT، JOIN، CTE، Window Functions، DML/DDL، الفهارس، الأمان |

## لغات البرمجة النصية والأتمتة

| الملف | المحتوى |
|---|---|
| [python.md](python.md) | Python 3.11+: venv، الأنواع، f-strings، slicing، comprehensions، الديكوريتور، dataclass، pathlib |
| [ruby.md](ruby.md) | Ruby 3.2+: الأنواع، البلوكات، الأصناف والوحدات، الاستثناءات، Gemfile |
| [bash.md](bash.md) | Bash 5+: المتغيرات والمصفوفات، الاقتباس، الشروط، الحلقات، الأنابيب، getopts، trap |

## لغات المؤسسات (Enterprise)

| الملف | المحتوى |
|---|---|
| [java.md](java.md) | Java 17/21: الأنواع، المجموعات، Streams، الأصناف/record، الاستثناءات، الخيوط، Maven |
| [csharp.md](csharp.md) | C# 12 / .NET 8: الأنواع، الخصائص، LINQ، async/await، الملفات وJSON، dotnet CLI |

## مراجع عامة

| الملف | المحتوى |
|---|---|
| [symbols.md](symbols.md) | الرموز: العمليات عبر اللغات، أسبقية العمليات، المؤشرات، تنسيق printf/f-strings، الهروب، الرياضيات |

## إضافة لغة جديدة

1. أنشئ ملفاً باسم اللغة (`kotlin.md`, `swift.md`, …) في هذا المجلد مع نسخته الإنجليزية في `../en/`.
2. ابدأ بجدول الأنواع ثم البنية الأساسية ثم الأخطاء الشائعة.
3. أضف سطراً في `../README.md` وفي هذا الفهرس.
