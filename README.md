# MyRecapV2
Aplikasi Rekap SKCK, Izin Keramaian, Pendapatan dan Belanja


Source aplikasi My Recap V2 telah ditambahkan. Build APK otomatis menggunakan GitHub Actions.


MyRecapV3 APK build triggered from GitHub Actions. App entry: `myrecapv3.html`.

Build latest login bugfix commit 4d253586.

Build trigger: fixed JavaScript syntax error blocking login; operator password 123456.

MyRecapV3 full module wiring update: SKCK, izin keramaian, expense delete, share/PDF, offline storage, login button fix. Build APK latest.

Android compatibility configuration updated: minSdk API 23 (Android 6+), target/compile API 35. Build current APK.

Dashboard reordered and monthly income/expense stats updated. Build latest APK.

UI form updated: photo > recommendation number > auto number > applicant name > save button.

Dashboard menu cards compacted for tall 9:16 Android phone screens.

Dashboard cards compact layout updated (108px base / 98px narrow screens); all existing menu onclick actions retained.

Dashboard tiles now use uniform fixed heights for all four menu cards.

Dashboard now uses uniform 116px cards for all eight stat/menu tiles; responsive 108px compact layout on narrow Android screens.

Dashboard live clock added; daily SKCK/permit records remain date-separated and archived in local storage across midnight.

Daily recap sheets now use a stable local date key, save records immediately before rendering, and retain previous-day records as archive.

Monthly income detail redesigned with month picker and separate SKCK left / permit right breakdown panels.

Expense module updated: category/description, item name, amount, receipt/product photo, daily numbered table, photo review, delete-by-record ID.

Expense form now has Belanja ATK/Operasional dropdown, requires receipt/item photo, and displays daily rows No | Photo | Category | Item | Price | Delete.

Added compact mobile CSS optimized for narrow 6.19-inch Android portrait layouts, smaller dashboard cards/forms and reduced horizontal overflow; existing feature handlers untouched.

Responsive UI sizing adjusted upward for 6.19-inch phone readability; expense recap table uses fixed compact column widths and no horizontal scroll.

Dashboard updated: removed separate monthly income and expense summary cards, retained combined Keuangan & Saldo Bulanan panel with income, expense, and net balance figures.

Monthly finance UI polished; income and expense totals are separately clickable, month selector filters history, income is split SKCK and permit columns, expenses show item/description/date/amount/photo.

Finance card adjusted for mobile: taller panel, vertically centered values, and overflow-safe currency amounts.

PDF exports now use bundled offline jsPDF and Android MediaStore to save directly to Download/MyRecapV3. Added PDF exports for shared recap and expense report.

Dashboard display update: Created by Agus Subardi, remove Offline label, align date/time inline.
