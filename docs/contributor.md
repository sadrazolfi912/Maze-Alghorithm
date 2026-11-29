# Maze-Alghorithm — قوانین مشارکت در پروژه

این سند برای تمام اعضای تیم‌های پروژه دانشگاهی الزامی است. هدف: کد قابل نگهداری، تقسیم مسئولیت شفاف، جلوگیری از تداخل و حذف ناخواسته فایل‌ها و تحویل قابل دفاع در دانشگاه.

## ۱. نقش‌ها و سطح اختیار

- مدیر مخزن (Maintainer): تخصیص تسک، تصمیم معماری، پذیرش تغییر دامنه، بازبینی نهایی، Merge به `main`، انتشار نسخه و تغییر تنظیمات مخزن.
- مسئول تسک: پیاده‌سازی، تست، مستندسازی، ارسال PR و رفع ایرادهای همان تسک.
- سایر اعضا: بازبینی و پیشنهاد اصلاح، بدون Merge یا Push مستقیم به `main`.
- هر عضو قبل از کار باید [tasks.md](./tasks.md) را مطالعه کند و تسک مشخص داشته باشد. هیچ‌کس بدون هماهنگی مسئولیت فرد دیگری را تغییر ندهد.
- حتی اگر به‌صورت فنی مجوز Write وجود دارد، Merge بدون تصمیم مدیر ممنوع است. این سند به‌تنهایی کنترل فنی GitHub ایجاد نمی‌کند؛ مدیر باید حفاظت Branch را تنظیم کند.

## ۲. راه‌اندازی محیط توسعه

```bash
git clone https://github.com/sadrazolfi912/Maze-Alghorithm.git
cd Maze-Alghorithm
git status
git switch main
git pull --ff-only origin main
```

در صورت تغییر URL مخزن، از URL رسمی مدیر استفاده کنید. از README، lockfile، package manager و نسخه‌های تعیین‌شده در مخزن پیروی کنید. نصب وابستگی، dev/build/test و Docker را مطابق اسکریپت‌های واقعی انجام دهید؛ اگر اسکریپت هنوز وجود ندارد، در Issue گزارش کنید، نه اینکه نتیجه ساختگی ثبت کنید. وابستگی سراسری و غیرضروری نصب نکنید؛ فایل تنظیمات شخصی یا مسیر مطلق سیستم را commit نکنید.

## ۳. قوانین ساخت Branch

همیشه از `main` به‌روز و working tree تمیز شروع کنید؛ اگر تغییرات ذخیره‌نشده دارید ابتدا آن‌ها را در شاخه صحیح حفظ کنید. از دستورات زیر به عنوان مثال استفاده کنید:

```bash
git status
git switch main
git pull --ff-only origin main
git switch -c feat/core-004-dfs
```

الگو: `<type>/<task-id-lowercase>-<short-kebab-case-description>`.

| نوع | کاربرد | نمونه |
|---|---|---|
| feat | قابلیت جدید | `feat/core-004-dfs` |
| fix | رفع باگ دارای شناسه مصوب | `fix/core-015-invalid-path` |
| refactor | بهبود ساختار بدون تغییر رفتار مورد انتظار | `refactor/core-016-solver-api` |
| test | تست | `test/l1-010-vanilla-acceptance` |
| docs | مستندات | `docs/doc-003-algorithms` |
| chore | نگهداری/زیرساخت | `chore/ops-002-docker-dev` |
| ci | CI/CD | `ci/ops-004-pull-request-checks` |

شناسه‌های CORE-015/016 صرفاً مثال تسک جدید هستند و باید ابتدا توسط مدیر تخصیص داده شوند. برای تسک‌های موجود، نام دقیق Branch از جدول tasks.md الزامی است. شاخه مشترک برای کارهای مستقل، نام مبهم و تغییر مستقیم `main` ممنوع است.

## ۴. استاندارد Commit و Push

الگو: `type(scope): short imperative description [TASK-ID]`، انگلیسی و کوتاه؛ هر Commit یک تغییر منطقی مستقل داشته باشد.

```text
feat(core): implement DFS solver [CORE-004]
test(core): cover unreachable maze [CORE-004]
docs(core): explain DFS limitations [CORE-004]
```

قبل از Commit:

```bash
git status
git diff
# فقط فایل‌های مرتبط با تسک را stage کنید؛ نام واقعی را جایگزین کنید
git add <changed-files>
git diff --cached
git commit -m "feat(core): implement DFS solver [CORE-004]"
git push -u origin feat/core-004-dfs
```

در Pushهای بعدی روی همان Branch، `git push` کافی است. `git add .` یا `git add -A` را بدون بررسی تمام فایل‌های تغییرکرده استفاده نکنید. پیام‌هایی مانند `update`، `final` و `fix everything` قابل پذیرش نیستند. بازنویسی تاریخچه و force-push مجاز نیست مگر با دستور صریح مدیر و هماهنگی اعضای همان Branch؛ روی `main` ممنوع است.

## ۵. همگام‌سازی و حل Conflict

روی Branch خودتان و با working tree تمیز:

```bash
git status
git fetch origin
git merge origin/main
```

اگر تعارض رخ داد، فایل‌های مشخص‌شده را بررسی کنید، با مالک بخش در صورت نیاز هماهنگ شوید، conflict markerها را حذف و تست را دوباره اجرا کنید؛ سپس فایل‌های حل‌شده را stage و Commit کنید. اگر قادر به حل نیستید، `git merge --abort` (فقط در Merge در جریان) و گزارش به مدیر. انتخاب کورکورانه ours/theirs یا پاک‌کردن تغییرات هم‌تیمی ممنوع است. هرگز از `git reset --hard`، `git clean -fdx`، حذف بازگشتی پوشه‌ها یا دستورات پاکسازی خارج از محدوده تسک بدون تأیید صریح و بررسی نسخه پشتیبان استفاده نکنید.

## ۶. معماری و محدوده تغییرات

| بخش | قانون |
|---|---|
| `packages/maze-core` | منطق خالص JS، مستقل از DOM، React، Next.js و مرورگر؛ قرارداد عمومی مشترک |
| `apps/level-1-vanilla` | HTML/CSS/Vanilla JS؛ استفاده از هسته؛ بدون framework رابط کاربری |
| `apps/level-2-nextjs` | Next.js/React، state و UI؛ استفاده از هسته؛ عدم تکرار الگوریتم‌ها |
| `infrastructure`, `scripts`, `.github`, `tests` | زیرساخت و تست مطابق قرارداد تیم‌ها، تغییر تنظیمات حساس فقط با هماهنگی |
| `docs` | مستندات واقعی، به‌روز، متناسب با سورس و نتایج تست |

Backend یا پایگاه‌داده سروری لازم نیست. Docker ابزار توسعه و تحویل است، نه منبع منطق بازی. هیچ سرویس، framework، پکیج یا تغییر معماری غیرضروری بدون تأیید اضافه نشود. تغییر API عمومی و schema ذخیره نیازمند هماهنگی هر دو تیم UI و تست سازگاری است. Lockfile، تنظیمات CI، فایل‌های مشترک و تغییر نام/جابجایی فایل‌ها را بدون هماهنگی مالک بخش تغییر ندهید.

## ۷. استاندارد کدنویسی

- نام متغیر و تابع معنادار انگلیسی؛ camelCase برای توابع/متغیرها، PascalCase برای کلاس و کامپوننت، و قرارداد موجود برای فایل‌ها.
- از formatter و linter موجود پیروی کنید؛ همه فایل‌های غیرمرتبط را صرفاً برای تغییر قالب ویرایش نکنید.
- توابع کوچک و قابل تست؛ جداسازی UI، domain، state و storage؛ حذف تکرار منطق؛ بدون magic number غیرتوضیحی.
- ورودی‌ها را اعتبارسنجی کنید؛ error handling روشن؛ از catch خالی، swallow error، داده ساختگی به جای منطق واقعی، TODO حیاتی، کد مرده و console.log توسعه‌ای غیرضروری پرهیز کنید.
- کامنت برای توضیح «چرا»، قرارداد، invariant و منطق پیچیده؛ نه توضیح خط به خط بدیهیات. توضیحات آموزشی الگوریتم‌ها باید قابل دفاع توسط عضو تیم باشند.
- اگر TypeScript در پیکربندی پروژه وجود دارد، strict/typecheck را حفظ کنید؛ از `any` و خاموش کردن قواعد تست/نوع برای پنهان کردن ایراد خودداری کنید.
- حرکت، وضعیت شروع/پایان، مرزها، وزن و دیوارها مطابق قرارداد Core باشد. DFS الزاماً shortest path نیست؛ BFS فقط در هزینه یکنواخت، Dijkstra با وزن غیرمنفی و A* با heuristic مجاز بهینگی دارند.
- خروجی الگوریتم و ترتیب visited قابل آزمون باشد؛ Seed و fixture ثابت برای تکرار تست؛ زمان انیمیشن و محاسبه الگوریتم جدا گزارش شوند.

## ۸. UI، دسترس‌پذیری و عملکرد

- سبک یکپارچه، فارسی RTL در صفحات فارسی، تم روشن/تاریک، عرض موبایل و دسکتاپ؛ عناصر تعاملی دارای label، focus و کنتراست کافی باشند.
- ورودی کیبورد و لمس را بررسی کنید؛ وضعیت disabled/loading/error/empty در بخش مرتبط؛ پیام نبود مسیر واضح باشد.
- در UI از هسته استفاده کنید و وضعیت الگوریتم را دستی جعل نکنید. در pause/resume/reset/unmount، timer و listener و animation را کنترل/پاکسازی کنید.
- از re-render و DOM update غیرضروری، loop مسدودکننده طولانی، دارایی بسیار سنگین و animation غیرقابل توقف جلوگیری کنید. عملکرد 50×50 را با شواهد ثبت کنید، نه ادعای کلی.
- تصویر، فونت، صوت و کد خارجی فقط با مجوز سازگار با پروژه، ذکر منبع و رعایت attribution. فایل اصلی مجوز را بدون هماهنگی حذف نکنید.

## ۹. امنیت و حفاظت فایل‌ها

- هیچ password، token، SSH key، `.env` واقعی، اطلاعات شخصی یا URL خصوصی حساس را وارد Git/PR/اسکرین‌شات نکنید.
- `.gitignore` را مطابق پروژه حفظ کنید؛ `node_modules/`، `.next/`، cache، coverage، build و artifactهای محلی را commit نکنید مگر artifact مصوب تحویل با تصمیم مدیر.
- فایل JSON واردشده را داده غیرقابل اعتماد بدانید؛ schema، ابعاد، نوع و اندازه مجاز را بررسی کنید؛ اجرای کد از فایل یا تزریق HTML ممنوع.
- تغییرات و دستورات تولیدشده با AI را قبل از اجرا بررسی کنید؛ مسئول تسک مسئول صحت نهایی است. ابزار AI نباید بدون بررسی فایل‌ها را حذف، secrets را بخواند/منتشر کند، پکیج نامعلوم نصب کند یا روی `main` Push/Merge کند.
- کد دیگران را بدون اجازه یا ذکر منبع به نام خود ثبت نکنید. تمام اعضا باید قادر به توضیح بخش خود به استاد باشند.

## ۱۰. تست قبل از Pull Request

فرمان‌های واقعی را از README و package.json بخوانید. نمونه (فقط اگر workspace چنین scriptهایی دارد و از npm استفاده می‌کند):

```bash
npm ci
npm run lint
npm run test
npm run build
```

Typecheck و E2E را نیز در صورت تعریف، با فرمان واقعی پروژه اجرا کنید. نبود script یا خطای محیط را صادقانه گزارش کنید؛ عدم اجرای تست مساوی PASS نیست.

| تغییر | حداقل شواهد لازم |
|---|---|
| الگوریتم | unit tests مسیر معتبر، نبود مسیر، start=goal و شرط بهینگی متناسب |
| Generator | ابعاد 10/20/50، Seed و اتصال مسیر |
| موتور/ذخیره | برخورد/برد/ریست و فایل JSON معتبر/نامعتبر |
| UI | اجرای واقعی مرورگر، تعامل، حالت خطا و عرض موبایل؛ اسکرین‌شات برای تغییر بصری |
| زیرساخت | اجرای پاک، build و smoke؛ ثبت محیط و فرمان |
| مستندات | بررسی صحت متن، لینک‌ها و دستورات ذکرشده |

هر باگ رفع‌شده تا حد امکان تست رگرسیون داشته باشد. تست موجود را برای سبز کردن CI حذف یا تضعیف نکنید. PR نباید رگرسیون شناخته‌شده ایجاد کند؛ مانع غیرقابل رفع را با دلیل به مدیر گزارش دهید.

## ۱۱. ارسال Pull Request (PR)

پس از تکمیل تسک و Push:

1. مخزن GitHub را باز کنید و Compare & pull request یا New pull request را انتخاب کنید.
2. Base: `main`؛ Compare: Branch دقیق تسک.
3. عنوان نمونه: `[CORE-004] Implement DFS solver`.
4. توضیحات را با قالب زیر تکمیل کنید؛ Issue واقعی را لینک کنید، مدیر را reviewer قرار دهید و در صورت امکان label مناسب بزنید.
5. تا زمان تکمیل، در صورت نیاز Draft PR بسازید؛ پس از تکمیل به Ready for review تبدیل کنید.
6. CI و نظرهای بازبین را بررسی کنید؛ اصلاحات را روی همان Branch Commit و Push کنید. PR جدید برای رفع نظرهای همان PR لازم نیست.
7. **خودتان Merge نکنید. فقط مدیر مخزن بعد از بررسی نهایی Merge می‌کند.** حتی اگر CI سبز و عضو دیگری موافق باشد، مجوز Merge نیست.

### قالب توضیحات PR (کپی کنید)

```markdown
## Task
- ID: CORE-004
- Issue: #<actual-issue-number>
- Branch: feat/core-004-dfs

## Summary
- ...

## Changes / affected files
- ...

## Acceptance criteria
- [ ] Criterion 1 (evidence: ...)
- [ ] Criterion 2 (evidence: ...)

## Tests actually executed
- Command: ...
- Result: PASS / FAIL / NOT RUN
- Environment: ...

## Screenshots / reproduction steps
- ... (or N/A with reason)

## Known limitations / blockers
- None / ...

## Checklist
- [ ] Scope and branch match the assigned task
- [ ] Tests added or updated where appropriate
- [ ] Existing tests and relevant checks passed
- [ ] Documentation updated where necessary
- [ ] No secrets, generated files or unrelated changes
- [ ] Ready for maintainer review
```

در صورت استفاده از `Closes #...` فقط شماره واقعی Issue مربوط به تسک را وارد کنید. بسته شدن Issue به‌تنهایی اثبات تکمیل یا Merge نیست.

## ۱۲. فرایند Review و Merge (فقط مدیر)

مدیر دامنه، diff، تست، معیار پذیرش، قرارداد مشترک، امنیت، Conflict، CI و مستندات را بررسی می‌کند. در صورت نقص Request changes می‌دهد. مسئول تسک باید اصلاحات را انجام داده و شواهد جدید ثبت کند. پس از تأیید، مدیر Merge را انجام می‌دهد (ترجیح پیشنهادی: Squash and merge با حفظ attribution و شناسه تسک). روش نهایی Merge با تصمیم مدیر است. سپس وضعیت Issue/تسک ثبت و در صورت اطمینان از Merge، Branch تمام‌شده حذف می‌شود.

پس از Merge، عضو تیم برای تسک بعدی دوباره از `main` به‌روز Branch می‌سازد، نه از شاخه قبلی. هرگز بدون هماهنگی revert یا تغییر مستقیم `main` انجام ندهید.

## ۱۳. تنظیمات پیشنهادی GitHub (مسئول مدیر)

در Settings مخزن، Rulesets یا Branch protection را برای `main` پیکربندی و عملاً آزمایش کنید؛ نام و دسترسی گزینه‌ها به نوع مالکیت، visibility و plan بستگی دارد.

- Require a pull request before merging؛ حداقل یک approval مناسب، ترجیحاً از مدیر مستقل از نویسنده.
- Require status checks پس از ایجاد و مشاهده نام واقعی checkهای CI؛ Require conversation resolution؛ در صورت امکان stale approvals را با Commit جدید لغو کنید.
- جلوگیری از Force push و Delete شاخه main؛ اعمال قانون به مدیران/بای‌پس‌ها تا حدی که طرح و سیاست مخزن اجازه می‌دهد.
- برای اجبار واقعی «فقط مدیر Merge کند»، قابلیت محدودسازی به‌روزرسانی/Push به actorهای مجاز یا نقش‌های مناسب را بررسی کنید و فقط مدیر را مجاز کنید؛ در تنظیمات پشتیبانی‌شده، actorهای استثنا نباید به اعضای عادی اجازه دور زدن حفاظت بدهند. این گزینه در همه انواع مخزن/طرح موجود نیست. Require approval به‌تنهایی الزام Merge فقط توسط مدیر را تضمین نمی‌کند.
- اگر محدودیت فنی در دسترس نیست، آن را به‌عنوان محدودیت ثبت کنید؛ سیاست تیمی را اعمال کنید و در صورت امکان از fork و PR با دسترسی پایه مناسب برای همکاران استفاده کنید.
- با یک حساب عضو آزمایشی بررسی کنید: Push مستقیم main رد شود؛ ایجاد Branch و PR مجاز باشد؛ Merge توسط عضو رد شود (اگر قابلیت لازم موجود است)؛ مدیر بتواند PR تأییدشده را Merge کند. حساب مدیر نیز نباید بی‌دلیل CI/Review را دور بزند. برای PR نوشته‌شده توسط خود مدیر، بازبین مستقل تعیین شود.

## ۱۴. ممنوعیت‌ها و نحوه گزارش مشکل

Push مستقیم به main، Merge توسط عضو، Force push بدون اجازه، حذف فایل دیگران، بازنویسی تاریخچه، انتشار secret، استفاده از وابستگی بی‌مجوز، تغییر دامنه تسک و گزارش تست غیرواقعی ممنوع است. در صورت بروز خطا، شناسه تسک، Branch، Commit، فرمان، خروجی خطا (بدون secrets)، مراحل بازتولید، اثر خطا و پیشنهاد رفع را در Issue یا PR ثبت کنید. بدون هماهنگی اقدام مخرب انجام ندهید.

## ۱۵. معیار پایان مشارکت

پایان کار یعنی معیارهای تسک برقرار، شواهد تست ثبت، تغییرات پذیرفته و PR توسط مدیر Merge شده است. Push، باز کردن PR یا اجرای موفق فقط یک تست به‌تنهایی معادل پایان کار نیست.

## Additional mandatory review and coordination rules

- Before implementation, claim or create an issue and agree on file ownership and acceptance criteria with the maintainer.
- Request at least one teammate review; the maintainer makes the final merge decision. Passing CI checks are required once CI is available.
- Discuss dependency additions and license decisions with the team before implementation.
- Prefer squash merge and remove completed feature branches only after the maintainer verifies the merge.
- The authoritative branch naming convention is in [tasks.md](./tasks.md); it supersedes older examples in repository setup notes.
