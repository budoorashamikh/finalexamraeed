<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نموذج اختبار - مادة لغتي</title>
    <!-- تحميل خط النسخ من Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Naskh+Arabic:wght@400;700&display=swap" rel="stylesheet">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* إعدادات الخط الأساسية والخلفية البيضاء النقية */
        body {
            font-family: 'Noto Naskh Arabic', serif;
            background-color: #FFFFFF;
            color: #000000;
            margin: 0;
            padding: 0;
            -webkit-print-color-adjust: exact;
            print-color-adjust: exact;
        }
        /* ورقة الاختبار بمقاس قريب من A4 */
        .exam-paper {
            max-width: 840px;
            margin: 0 auto;
            background: #FFFFFF;
            padding: 28px 36px;
        }
        /* خط سميك للأسئلة والعناوين */
        .q-title {
            font-weight: 700;
            color: #000000;
        }
        /* خط نحيف/عادي للفقرات والخيارات */
        .q-text {
            font-weight: 400;
            color: #000000;
        }
        /* مدخلات نصية شفافة على خط سفلي */
        .inline-input {
            border: none;
            border-bottom: 1px solid #000000;
            background: transparent;
            font-family: 'Noto Naskh Arabic', serif;
            font-weight: 400;
            font-size: 1rem;
            color: #000000;
            outline: none;
            padding: 0 4px;
            text-align: center;
        }
        .inline-input:focus {
            border-bottom-width: 2px;
        }
        /* نظام الثلاث خطوط للكتابة */
        .three-line-box {
            position: relative;
            width: 100%;
            height: 62px;
            margin: 8px 0 12px 0;
        }
        .three-lines-svg {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }
        .three-line-input {
            position: relative;
            z-index: 2;
            width: 100%;
            height: 100%;
            background: transparent;
            border: none;
            outline: none;
            font-family: 'Noto Naskh Arabic', serif;
            font-size: 1.45rem;
            font-weight: 400;
            color: #000000;
            padding: 0 8px;
            line-height: 54px;
        }
        /* بطاقات السحب والإفلات */
        .draggable-chip {
            border: 1.5px solid #000000;
            background-color: #FFFFFF;
            color: #000000;
            padding: 4px 12px;
            border-radius: 6px;
            cursor: grab;
            user-select: none;
            transition: transform 0.12s ease, background-color 0.15s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-weight: 400;
        }
        .draggable-chip:active {
            cursor: grabbing;
        }
        .draggable-chip.dragging {
            opacity: 0.45;
        }
        .draggable-chip.selected-chip {
            background-color: #000000;
            color: #FFFFFF;
        }
        /* مناطق الإفلات */
        .drop-zone {
            border: 1.5px dashed #666666;
            border-radius: 6px;
            min-height: 50px;
            padding: 8px;
            transition: background-color 0.15s ease, border-color 0.15s ease;
        }
        .drop-zone.drag-over {
            background-color: #f3f4f6;
            border-color: #000000;
            border-style: solid;
        }
        /* خيارات إكمال الفراغ القابلة للنقر */
        .blank-slot {
            display: inline-block;
            min-width: 90px;
            border-bottom: 1.5px solid #000000;
            text-align: center;
            padding: 0 8px;
            margin: 0 4px;
            font-weight: 700;
            color: #000000;
        }
        .choice-btn {
            border: 1px solid #000000;
            background: #FFFFFF;
            color: #000000;
            padding: 1px 10px;
            border-radius: 4px;
            cursor: pointer;
            font-family: 'Noto Naskh Arabic', serif;
            transition: background-color 0.15s ease, color 0.15s ease;
        }
        .choice-btn:hover {
            background: #f3f4f6;
        }
        .choice-btn.active {
            background: #000000;
            color: #FFFFFF;
            font-weight: 700;
        }
        /* الجداول بحدود سوداء بسيطة */
        table.exam-table {
            width: 100%;
            border-collapse: collapse;
        }
        table.exam-table th,
        table.exam-table td {
            border: 1px solid #000000;
            padding: 6px 10px;
            text-align: center;
            color: #000000;
            vertical-align: top;
        }
        table.exam-table th {
            font-weight: 700;
        }
        /* تمييز حالة التصحيح */
        .check-correct {
            border-color: #166534 !important;
            background-color: #f0fdf4 !important;
        }
        .check-wrong {
            border-color: #991b1b !important;
            background-color: #fef2f2 !important;
        }
        /* إعدادات الطباعة النظيفة على ورق A4 */
        @media print {
            @page {
                size: A4;
                margin: 12mm 14mm;
            }
            body {
                background: #FFFFFF !important;
            }
            .exam-paper {
                max-width: 100%;
                padding: 0;
                margin: 0;
            }
            .no-print {
                display: none !important;
            }
            section {
                page-break-inside: avoid;
                break-inside: avoid;
            }
            .drop-zone {
                border: 1px solid #000000;
            }
            select {
                -webkit-appearance: none;
                -moz-appearance: none;
                appearance: none;
                border: none;
                border-bottom: 1px solid #000000;
                background: transparent;
            }
            .check-correct, .check-wrong {
                background-color: #FFFFFF !important;
                border-color: #000000 !important;
            }
        }
    </style>
</head>
<body>
    <div class="exam-paper">
        <!-- ترويسة الاختبار البسيطة -->
        <header class="border-b border-black pb-3 mb-5">
            <div class="text-center mb-3">
                <h1 class="q-title text-2xl sm:text-3xl leading-snug">نموذج اختبار</h1>
                <div class="q-title text-xl sm:text-2xl mt-1">مادة لغتي</div>
            </div>
            <div class="flex flex-col sm:flex-row justify-between gap-2 text-base q-text pt-1">
                <div class="flex items-center gap-2 flex-1">
                    <span class="q-title whitespace-nowrap">الاسم:</span>
                    <input type="text" class="inline-input w-full text-right" aria-label="الاسم">
                </div>
                <div class="flex items-center gap-2 sm:w-48">
                    <span class="q-title whitespace-nowrap">الصف:</span>
                    <input type="text" class="inline-input w-full" aria-label="الصف">
                </div>
            </div>
        </header>
        <!-- السؤال الأول: الفهم والاستيعاب -->
        <section class="mb-6">
            <h2 class="q-title text-lg sm:text-xl mb-2">السؤال الأول: الفهم والاستيعاب</h2>
            <!-- نص القراءة -->
            <div class="border border-black p-3 sm:p-4 mb-4 q-text text-lg leading-9 text-justify rounded">
                «فِي حِصَّةِ الْقِرَاءَةِ، صَحِبَ الْمُعَلِّمُ التَّلَامِيذَ إِلَى مَكْتَبَةِ الْمَدْرَسَةِ؛ لِلْقِرَاءَةِ وَالْإِطْلَاعِ. رَأَى الْمُعَلِّمُ فَوَّازًا يَجْلِسُ حَزِينًا، فَسَأَلَهُ عَنْ سَبَبِ حُزْنِهِ. قَالَ فَوَّازٌ: لَقَدْ طَلَبَ مِنِّي جَدِّي أَنْ أَخْفِضَ صَوْتَ التِّلْفَازِ فَلَمْ أَفْعَلْ، وَعَلَيَّ أَنْ أَعْتَذِرَ إِلَيْهِ وَأَطْلُبَ السَّمَاحَ مِنْهُ. قَالَ الْمُعَلِّمُ: إِنَّ الْجَدَّ عَطُوفٌ حَنُونٌ، وَسَيُسَامِحُكَ إِنْ شَاءَ اللَّهُ.»
            </div>
            <!-- أ- الاستخراج -->
            <div class="mb-5">
                <h3 class="q-title text-base sm:text-lg mb-2">أ- استخرج من النص ما يأتي:</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-x-6 gap-y-3 q-text text-base">
                    <div class="flex items-center justify-between gap-2">
                        <span>1. كلمة بها (ال) القمرية:</span>
                        <input type="text" class="inline-input w-40">
                    </div>
                    <div class="flex items-center justify-between gap-2">
                        <span>2. كلمة بها (ال) الشمسية:</span>
                        <input type="text" class="inline-input w-40">
                    </div>
                    <div class="flex items-center justify-between gap-2">
                        <span>3. كلمة بها حرف مشدد:</span>
                        <input type="text" class="inline-input w-40">
                    </div>
                    <div class="flex items-center justify-between gap-2">
                        <span>4. كلمة مختومة بتاء مربوطة:</span>
                        <input type="text" class="inline-input w-40">
                    </div>
                    <div class="flex items-center justify-between gap-2">
                        <span>5. كلمة بها تنوين فتح:</span>
                        <input type="text" class="inline-input w-40">
                    </div>
                    <div class="flex items-center justify-between gap-2">
                        <span>6. فعل:</span>
                        <input type="text" class="inline-input w-40">
                    </div>
                </div>
            </div>
            <!-- ب- الاختيار من متعدد -->
            <div class="mb-5">
                <h3 class="q-title text-base sm:text-lg mb-2">ب- اختر الإجابة الصحيحة مما بين القوسين:</h3>
                <ol class="space-y-2.5 q-text text-base list-decimal pr-5">
                    <li>
                        <span>معنى كلمة (عَطُوفٌ):</span>
                        <span class="mr-2 inline-flex flex-wrap gap-3">
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b1" class="accent-black"> شديد</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b1" class="accent-black"> رحيم</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b1" class="accent-black"> غاضب</label>
                        </span>
                    </li>
                    <li>
                        <span>ضد كلمة (حَزِينًا):</span>
                        <span class="mr-2 inline-flex flex-wrap gap-3">
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b2" class="accent-black"> باكيًا</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b2" class="accent-black"> سعيدًا</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b2" class="accent-black"> متعبًا</label>
                        </span>
                    </li>
                    <li>
                        <span>اصطحب المعلم التلاميذ إلى:</span>
                        <span class="mr-2 inline-flex flex-wrap gap-3">
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b3" class="accent-black"> مكتبة المدرسة</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b3" class="accent-black"> ملعب الحي</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b3" class="accent-black"> السوق</label>
                        </span>
                    </li>
                    <li>
                        <span>غضب الجد من فواز لأنه:</span>
                        <span class="mr-2 inline-flex flex-wrap gap-3">
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b4" class="accent-black"> نسي واجبه</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b4" class="accent-black"> لم يخفض صوت التلفاز</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b4" class="accent-black"> تأخر عن الحافلة</label>
                        </span>
                    </li>
                    <li>
                        <span>القيمة التي نتعلمها من النص:</span>
                        <span class="mr-2 inline-flex flex-wrap gap-3">
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b5" class="accent-black"> الاعتذار واحترام الكبير</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b5" class="accent-black"> السفر المبكر</label>
                            <label class="inline-flex items-center gap-1 cursor-pointer"><input type="radio" name="b5" class="accent-black"> كثرة المزاح</label>
                        </span>
                    </li>
                </ol>
            </div>
            <!-- ج- ترتيب الجمل بالسحب والإفلات -->
            <div>
                <h3 class="q-title text-base sm:text-lg mb-2">ج- رتب الجمل الآتية بالسحب والإفلات (1 – 2 – 3):</h3>
                <div class="space-y-2" id="sentence-order-container">
                    <div class="flex items-center gap-3">
                        <span class="q-title w-7 h-7 border border-black rounded flex items-center justify-center shrink-0">1</span>
                        <div class="drop-zone flex-1 flex items-center" data-slot="1" data-group="sentences"></div>
                    </div>
                    <div class="flex items-center gap-3">
                        <span class="q-title w-7 h-7 border border-black rounded flex items-center justify-center shrink-0">2</span>
                        <div class="drop-zone flex-1 flex items-center" data-slot="2" data-group="sentences"></div>
                    </div>
                    <div class="flex items-center gap-3">
                        <span class="q-title w-7 h-7 border border-black rounded flex items-center justify-center shrink-0">3</span>
                        <div class="drop-zone flex-1 flex items-center" data-slot="3" data-group="sentences"></div>
                    </div>
                </div>
                <!-- بنك الجمل القابلة للسحب -->
                <div id="sentence-bank" class="mt-3 flex flex-col gap-2 drop-zone" data-group="sentences" data-bank="true">
                    <div class="draggable-chip w-full justify-start text-base" draggable="true" data-id="s3" data-order="3" data-group="sentences">وَرَاحَا يَلْعَبَانِ مَعًا بِسُرُورٍ.</div>
                    <div class="draggable-chip w-full justify-start text-base" draggable="true" data-id="s1" data-order="1" data-group="sentences">نَدِمَ عَمَّارٌ عَلَى تَسَرُّعِهِ.</div>
                    <div class="draggable-chip w-full justify-start text-base" draggable="true" data-id="s2" data-order="2" data-group="sentences">وَاعْتَذَرَ إِلَى خَالِدٍ وَطَلَبَ مِنْهُ السَّمَاحَ.</div>
                </div>
                <!-- ثلاث خطوط لكتابة جملة إضافية -->
                <div class="mt-3">
                    <div class="q-text text-sm mb-1">اكتب جملة إضافية تُظهر أثر الاعتذار:</div>
                    <div class="three-line-box">
                        <svg class="three-lines-svg" viewBox="0 0 1000 62" preserveAspectRatio="none" aria-hidden="true">
                            <line x1="0" y1="12" x2="1000" y2="12" stroke="#6c756c" stroke-width="1.2"/>
                            <line x1="0" y1="31" x2="1000" y2="31" stroke="#6c756c" stroke-width="1.2"/>
                            <line x1="0" y1="50" x2="1000" y2="50" stroke="#6c756c" stroke-width="1.2"/>
                        </svg>
                        <input type="text" class="three-line-input" aria-label="جملة إضافية">
                    </div>
                </div>
            </div>
        </section>
        <hr class="border-black my-5">
        <!-- السؤال الثاني: التراكيب والأساليب اللغوية -->
        <section class="mb-6">
            <h2 class="q-title text-lg sm:text-xl mb-3">السؤال الثاني: التراكيب والأساليب اللغوية</h2>
            <!-- أ- صل كل جملة بالأسلوب المناسب -->
            <div class="mb-5">
                <h3 class="q-title text-base sm:text-lg mb-2">أ- صل كل جملة بالأسلوب المناسب لها:</h3>
                <table class="exam-table q-text text-base">
                    <thead>
                        <tr>
                            <th class="w-1/2">الجملة</th>
                            <th class="w-1/2">الأسلوب المناسب</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="text-right pr-3">«إِنَّ الْجَدَّ عَطُوفٌ»</td>
                            <td>
                                <select class="w-full text-center bg-transparent outline-none py-1 cursor-pointer style-select" data-answer="توكيد">
                                    <option value="">اختر...</option>
                                    <option value="نهي">أسلوب نهي</option>
                                    <option value="استفهام">أسلوب استفهام</option>
                                    <option value="توكيد">أسلوب توكيد</option>
                                    <option value="دعاء">أسلوب دعاء</option>
                                </select>
                            </td>
                        </tr>
                        <tr>
                            <td class="text-right pr-3">«لَا تَقْطِفْ أَزْهَارَ الْحَدِيقَةِ»</td>
                            <td>
                                <select class="w-full text-center bg-transparent outline-none py-1 cursor-pointer style-select" data-answer="نهي">
                                    <option value="">اختر...</option>
                                    <option value="نهي">أسلوب نهي</option>
                                    <option value="استفهام">أسلوب استفهام</option>
                                    <option value="توكيد">أسلوب توكيد</option>
                                    <option value="دعاء">أسلوب دعاء</option>
                                </select>
                            </td>
                        </tr>
                        <tr>
                            <td class="text-right pr-3">«اللَّهُمَّ احْفَظْ وَطَنِي»</td>
                            <td>
                                <select class="w-full text-center bg-transparent outline-none py-1 cursor-pointer style-select" data-answer="دعاء">
                                    <option value="">اختر...</option>
                                    <option value="نهي">أسلوب نهي</option>
                                    <option value="استفهام">أسلوب استفهام</option>
                                    <option value="توكيد">أسلوب توكيد</option>
                                    <option value="دعاء">أسلوب دعاء</option>
                                </select>
                            </td>
                        </tr>
                        <tr>
                            <td class="text-right pr-3">«مَاذَا شَاهَدَ فَوَّازٌ؟»</td>
                            <td>
                                <select class="w-full text-center bg-transparent outline-none py-1 cursor-pointer style-select" data-answer="استفهام">
                                    <option value="">اختر...</option>
                                    <option value="نهي">أسلوب نهي</option>
                                    <option value="استفهام">أسلوب استفهام</option>
                                    <option value="توكيد">أسلوب توكيد</option>
                                    <option value="دعاء">أسلوب دعاء</option>
                                </select>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <!-- ب- تصنيف الكلمات بالسحب والإفلات -->
            <div class="mb-5">
                <h3 class="q-title text-base sm:text-lg mb-2">ب- صنّف الكلمات الآتية في الجدول بالسحب والإفلات:</h3>
                <!-- بنك الكلمات -->
                <div id="class-bank" class="drop-zone flex flex-wrap gap-2 justify-center mb-3" data-group="classify" data-bank="true">
                    <div class="draggable-chip text-base" draggable="true" data-id="c1" data-category="مثنى" data-group="classify">مَدِينَتَانِ</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="c2" data-category="جمع" data-group="classify">أَشْجَارٌ</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="c3" data-category="مفرد" data-group="classify">صَدِيقٌ</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="c4" data-category="مثنى" data-group="classify">طَالِبَانِ</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="c5" data-category="جمع" data-group="classify">مَنَازِلُ</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="c6" data-category="مفرد" data-group="classify">قَلَمٌ</div>
                </div>
                <!-- جدول التصنيف -->
                <table class="exam-table q-text text-base">
                    <thead>
                        <tr>
                            <th class="w-1/3">مفرد</th>
                            <th class="w-1/3">مثنى</th>
                            <th class="w-1/3">جمع</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><div class="drop-zone min-h-[82px] flex flex-wrap gap-2 justify-center content-start border-dashed" data-group="classify" data-category="مفرد"></div></td>
                            <td><div class="drop-zone min-h-[82px] flex flex-wrap gap-2 justify-center content-start border-dashed" data-group="classify" data-category="مثنى"></div></td>
                            <td><div class="drop-zone min-h-[82px] flex flex-wrap gap-2 justify-center content-start border-dashed" data-group="classify" data-category="جمع"></div></td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <!-- ج- إكمال الفراغ بالنقر على الكلمة من بين القوسين -->
            <div class="mb-5">
                <h3 class="q-title text-base sm:text-lg mb-2">ج- أكمل الفراغ بالنقر على الكلمة المناسبة من بين القوسين:</h3>
                <ol class="space-y-3 q-text text-base list-decimal pr-5">
                    <li class="blank-question" data-answer="تقرأ">
                        <span class="blank-slot"></span>
                        <span>نُورَةُ قِصَّةً مُفِيدَةً.</span>
                        <span class="mr-2 inline-flex items-center gap-1.5">
                            (
                            <button type="button" class="choice-btn" data-value="يقرأ">يقرأ</button>
                            –
                            <button type="button" class="choice-btn" data-value="تقرأ">تقرأ</button>
                            )
                        </span>
                    </li>
                    <li class="blank-question" data-answer="يطوفون">
                        <span>الْحُجَّاجُ</span>
                        <span class="blank-slot"></span>
                        <span>حَوْلَ الْكَعْبَةِ.</span>
                        <span class="mr-2 inline-flex items-center gap-1.5">
                            (
                            <button type="button" class="choice-btn" data-value="يطوف">يطوف</button>
                            –
                            <button type="button" class="choice-btn" data-value="يطوفون">يطوفون</button>
                            )
                        </span>
                    </li>
                    <li class="blank-question" data-answer="يسجدان">
                        <span>الْمُصَلِّيَانِ</span>
                        <span class="blank-slot"></span>
                        <span>خَشُوعًا.</span>
                        <span class="mr-2 inline-flex items-center gap-1.5">
                            (
                            <button type="button" class="choice-btn" data-value="يسجدان">يسجدان</button>
                            –
                            <button type="button" class="choice-btn" data-value="يسجدون">يسجدون</button>
                            )
                        </span>
                    </li>
                </ol>
            </div>
            <!-- د- التحليل الصوتي -->
            <div>
                <h3 class="q-title text-base sm:text-lg mb-2">د- حلّل الكلمتين الآتيتين إلى مقاطع صوتية وحروف:</h3>
                <div class="space-y-3 q-text text-base">
                    <div class="flex flex-wrap items-center gap-3">
                        <span class="q-title w-28">الْمَدْرَسَةُ:</span>
                        <div class="flex items-center gap-1.5">
                            <input type="text" class="w-12 h-9 border border-black rounded text-center outline-none">
                            <input type="text" class="w-12 h-9 border border-black rounded text-center outline-none">
                            <input type="text" class="w-12 h-9 border border-black rounded text-center outline-none">
                            <input type="text" class="w-12 h-9 border border-black rounded text-center outline-none">
                            <input type="text" class="w-12 h-9 border border-black rounded text-center outline-none">
                        </div>
                    </div>
                    <div class="flex flex-wrap items-center gap-3">
                        <span class="q-title w-28">هَاتِفٌ:</span>
                        <div class="flex items-center gap-1.5">
                            <input type="text" class="w-12 h-9 border border-black rounded text-center outline-none">
                            <input type="text" class="w-12 h-9 border border-black rounded text-center outline-none">
                            <input type="text" class="w-12 h-9 border border-black rounded text-center outline-none">
                        </div>
                    </div>
                </div>
            </div>
        </section>
        <hr class="border-black my-5">
        <!-- السؤال الثالث: المهارات الكتابية -->
        <section class="mb-6">
            <h2 class="q-title text-lg sm:text-xl mb-3">السؤال الثالث: المهارات الكتابية</h2>
            <!-- أ- ترتيب الكلمات لتكوين جملة مفيدة بالسحب والإفلات -->
            <div class="mb-5">
                <h3 class="q-title text-base sm:text-lg mb-2">أ- رتب الكلمات الآتية لتكون جملة مفيدة بالسحب والإفلات:</h3>
                <!-- بنك الكلمات المبعثرة -->
                <div id="word-bank" class="drop-zone flex flex-wrap gap-2 justify-center mb-2" data-group="words" data-bank="true">
                    <div class="draggable-chip text-base" draggable="true" data-id="w4" data-word="عَلَى" data-group="words">عَلَى</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="w3" data-word="فَوَّازًا" data-group="words">فَوَّازًا</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="w5" data-word="حُسْنِ" data-group="words">حُسْنِ</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="w1" data-word="شَكَرَ" data-group="words">شَكَرَ</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="w6" data-word="تَصَرُّفِهِ" data-group="words">تَصَرُّفِهِ</div>
                    <div class="draggable-chip text-base" draggable="true" data-id="w2" data-word="الْجَارُ" data-group="words">الْجَارُ</div>
                </div>
                <!-- منطقة تكوين الجملة -->
                <div id="word-target" class="drop-zone flex flex-wrap gap-2 items-center min-h-[54px] mb-2" data-group="words" data-target="true"></div>
                <!-- ثلاث خطوط لإعادة الكتابة بخط اليد -->
                <div class="three-line-box">
                    <svg class="three-lines-svg" viewBox="0 0 1000 62" preserveAspectRatio="none" aria-hidden="true">
                        <line x1="0" y1="12" x2="1000" y2="12" stroke="#6c756c" stroke-width="1.2"/>
                        <line x1="0" y1="31" x2="1000" y2="31" stroke="#6c756c" stroke-width="1.2"/>
                        <line x1="0" y1="50" x2="1000" y2="50" stroke="#6c756c" stroke-width="1.2"/>
                    </svg>
                    <input type="text" class="three-line-input" aria-label="اكتب الجملة المرتبة هنا">
                </div>
            </div>
            <!-- ب- خط النسخ -->
            <div class="mb-5">
                <h3 class="q-title text-base sm:text-lg mb-2">ب- ارسم العبارة الآتية بخط النسخ الجميل:</h3>
                <div class="q-text text-xl text-center py-2 mb-1">
                    «صِلَةُ الرَّحِمِ تَعْنِي زِيَارَةَ الْأَقَارِبِ وَالسُّؤَالَ عَنْهُمْ.»
                </div>
                <div class="three-line-box">
                    <svg class="three-lines-svg" viewBox="0 0 1000 62" preserveAspectRatio="none" aria-hidden="true">
                        <line x1="0" y1="12" x2="1000" y2="12" stroke="#6c756c" stroke-width="1.2"/>
                        <line x1="0" y1="31" x2="1000" y2="31" stroke="#6c756c" stroke-width="1.2"/>
                        <line x1="0" y1="50" x2="1000" y2="50" stroke="#6c756c" stroke-width="1.2"/>
                    </svg>
                    <input type="text" class="three-line-input" aria-label="اكتب عبارة خط النسخ هنا">
                </div>
            </div>
            <!-- ج- إملاء اختباري -->
            <div>
                <h3 class="q-title text-base sm:text-lg mb-2">ج- إملاء اختباري:</h3>
                <div class="no-print mb-2 flex flex-wrap items-center gap-2">
                    <button type="button" id="listen-imla-btn" class="border border-black bg-white text-black px-4 py-1.5 rounded text-sm font-bold cursor-pointer hover:bg-black hover:text-white transition-colors">
                        استمع للإملاء
                    </button>
                    <span id="imla-status" class="text-sm q-text"></span>
                    <button type="button" id="pick-imla-btn" class="hidden border border-black bg-white text-black px-3 py-1 rounded text-xs cursor-pointer hover:bg-gray-100">
                        اختيار ملف صوتي
                    </button>
                    <input type="file" id="imla-file-input" accept="audio/*" class="hidden">
                    <audio id="imla-audio" preload="none">
  <source src="./imla.mp3.m4a" type="audio/mp4" />
  <source src="./imla.m4a" type="audio/mp4" />
  <source src="./imla.mp3" type="audio/mpeg" />
</audio>
                </div>
                <div class="three-line-box">
                    <svg class="three-lines-svg" viewBox="0 0 1000 62" preserveAspectRatio="none" aria-hidden="true">
                        <line x1="0" y1="12" x2="1000" y2="12" stroke="#6c756c" stroke-width="1.2"/>
                        <line x1="0" y1="31" x2="1000" y2="31" stroke="#6c756c" stroke-width="1.2"/>
                        <line x1="0" y1="50" x2="1000" y2="50" stroke="#6c756c" stroke-width="1.2"/>
                    </svg>
                    <input type="text" class="three-line-input" aria-label="السطر الأول للإملاء">
                </div>
                <div class="three-line-box">
                    <svg class="three-lines-svg" viewBox="0 0 1000 62" preserveAspectRatio="none" aria-hidden="true">
                        <line x1="0" y1="12" x2="1000" y2="12" stroke="#6c756c" stroke-width="1.2"/>
                        <line x1="0" y1="31" x2="1000" y2="31" stroke="#6c756c" stroke-width="1.2"/>
                        <line x1="0" y1="50" x2="1000" y2="50" stroke="#6c756c" stroke-width="1.2"/>
                    </svg>
                    <input type="text" class="three-line-input" aria-label="السطر الثاني للإملاء">
                </div>
            </div>
        </section>
        <!-- شريط الإجراءات السفلي (يختفي عند الطباعة) -->
        <div class="no-print border-t border-black pt-4 mt-6 flex flex-col sm:flex-row items-center justify-center gap-3">
            <button type="button" id="check-btn" class="border border-black bg-black text-white px-6 py-2 rounded text-base font-bold cursor-pointer hover:bg-white hover:text-black transition-colors">
                تحقق من الإجابات
            </button>
            <button type="button" id="reset-btn" class="border border-black bg-white text-black px-6 py-2 rounded text-base font-bold cursor-pointer hover:bg-gray-100 transition-colors">
                إعادة ضبط
            </button>
            <button type="button" onclick="window.print()" class="border border-black bg-white text-black px-6 py-2 rounded text-base font-bold cursor-pointer hover:bg-gray-100 transition-colors">
                طباعة
            </button>
        </div>
        <div id="result-box" class="no-print hidden text-center mt-3 text-base font-bold text-black"></div>
    </div>
    <script>
        (function () {
            let draggedChip = null;
            let selectedChip = null; // بديل النقر/اللمس للسحب والإفلات
            // تفعيل السحب والإفلات + النقر لاختيار العنصر
            function initDraggables() {
                document.querySelectorAll('.draggable-chip').forEach(chip => {
                    chip.addEventListener('dragstart', () => {
                        draggedChip = chip;
                        chip.classList.add('dragging');
                    });
                    chip.addEventListener('dragend', () => {
                        chip.classList.remove('dragging');
                        draggedChip = null;
                    });
                    // دعم النقر/اللمس: انقر على البطاقة ثم انقر على المربع المطلوب
                    chip.addEventListener('click', (e) => {
                        e.stopPropagation();
                        if (selectedChip === chip) {
                            chip.classList.remove('selected-chip');
                            selectedChip = null;
                        } else {
                            if (selectedChip) selectedChip.classList.remove('selected-chip');
                            selectedChip = chip;
                            chip.classList.add('selected-chip');
                        }
                    });
                });
                document.querySelectorAll('.drop-zone').forEach(zone => {
                    zone.addEventListener('dragover', (e) => {
                        e.preventDefault();
                        if (draggedChip && draggedChip.dataset.group === zone.dataset.group) {
                            zone.classList.add('drag-over');
                        }
                    });
                    zone.addEventListener('dragleave', () => {
                        zone.classList.remove('drag-over');
                    });
                    zone.addEventListener('drop', (e) => {
                        e.preventDefault();
                        zone.classList.remove('drag-over');
                        if (!draggedChip || draggedChip.dataset.group !== zone.dataset.group) return;
                        moveChipToZone(draggedChip, zone);
                    });
                    // دعم النقر على المنطقة لنقل البطاقة المحددة
                    zone.addEventListener('click', () => {
                        if (!selectedChip || selectedChip.dataset.group !== zone.dataset.group) return;
                        moveChipToZone(selectedChip, zone);
                        selectedChip.classList.remove('selected-chip');
                        selectedChip = null;
                    });
                });
            }
            // نقل البطاقة إلى المنطقة المستهدفة مع التبديل إذا كانت خانة ترتيب الجمل ممتلئة
            function moveChipToZone(chip, zone) {
                const isSentenceSlot = zone.dataset.group === 'sentences' && !zone.dataset.bank;
                if (isSentenceSlot && zone.children.length > 0) {
                    const existing = zone.children[0];
                    const oldParent = chip.parentElement;
                    oldParent.appendChild(existing);
                }
                zone.appendChild(chip);
                clearFeedback();
            }
            // تفعيل النقر على الكلمات بين القوسين لإكمال الفراغ
            document.querySelectorAll('.blank-question').forEach(item => {
                const slot = item.querySelector('.blank-slot');
                const buttons = item.querySelectorAll('.choice-btn');
                buttons.forEach(btn => {
                    btn.addEventListener('click', () => {
                        buttons.forEach(b => b.classList.remove('active'));
                        btn.classList.add('active');
                        slot.textContent = btn.dataset.value;
                        item.dataset.selected = btn.dataset.value;
                        slot.classList.remove('check-correct', 'check-wrong');
                    });
                });
            });
            function clearFeedback() {
                document.querySelectorAll('.check-correct, .check-wrong').forEach(el => {
                    el.classList.remove('check-correct', 'check-wrong');
                });
                const resultBox = document.getElementById('result-box');
                resultBox.classList.add('hidden');
                resultBox.textContent = '';
            }
            // التحقق من الإجابات التفاعلية
            document.getElementById('check-btn').addEventListener('click', () => {
                clearFeedback();
                let correctCount = 0;
                let totalCount = 0;
                // 1) التحقق من ترتيب الجمل
                document.querySelectorAll('[data-group="sentences"][data-slot]').forEach(zone => {
                    totalCount++;
                    const chip = zone.querySelector('.draggable-chip');
                    if (chip && chip.dataset.order === zone.dataset.slot) {
                        zone.classList.add('check-correct');
                        correctCount++;
                    } else {
                        zone.classList.add('check-wrong');
                    }
                });
                // 2) التحقق من تصنيف الكلمات
                document.querySelectorAll('#class-bank .draggable-chip, td .drop-zone .draggable-chip').forEach(chip => {
                    if (chip.dataset.group !== 'classify') return;
                    totalCount++;
                    const parentZone = chip.parentElement;
                    if (!parentZone.dataset.bank && parentZone.dataset.category === chip.dataset.category) {
                        chip.classList.add('check-correct');
                        correctCount++;
                    } else {
                        chip.classList.add('check-wrong');
                    }
                });
                // 3) التحقق من إكمال الفراغ
                document.querySelectorAll('.blank-question').forEach(item => {
                    totalCount++;
                    const slot = item.querySelector('.blank-slot');
                    if (item.dataset.selected === item.dataset.answer) {
                        slot.classList.add('check-correct');
                        correctCount++;
                    } else {
                        slot.classList.add('check-wrong');
                    }
                });
                // 4) التحقق من ترتيب الكلمات لتكوين الجملة
                totalCount++;
                const wordTarget = document.getElementById('word-target');
                const formed = Array.from(wordTarget.querySelectorAll('.draggable-chip'))
                    .map(c => c.dataset.word)
                    .join(' ');
                if (formed === 'شَكَرَ الْجَارُ فَوَّازًا عَلَى حُسْنِ تَصَرُّفِهِ') {
                    wordTarget.classList.add('check-correct');
                    correctCount++;
                } else {
                    wordTarget.classList.add('check-wrong');
                }
                // عرض النتيجة
                const resultBox = document.getElementById('result-box');
                resultBox.textContent = `النتيجة في الأسئلة التفاعلية: ${correctCount} من ${totalCount}`;
                resultBox.classList.remove('hidden');
            });
            // زر إعادة الضبط
            document.getElementById('reset-btn').addEventListener('click', () => {
                // إعادة الجمل إلى البنك
                const sBank = document.getElementById('sentence-bank');
                ['s3', 's1', 's2'].forEach(id => {
                    const el = document.querySelector(`[data-id="${id}"]`);
                    if (el) sBank.appendChild(el);
                });
                // إعادة كلمات التصنيف إلى البنك
                const cBank = document.getElementById('class-bank');
                ['c1', 'c2', 'c3', 'c4', 'c5', 'c6'].forEach(id => {
                    const el = document.querySelector(`[data-id="${id}"]`);
                    if (el) cBank.appendChild(el);
                });
                // إعادة كلمات الترتيب إلى البنك
                const wBank = document.getElementById('word-bank');
                ['w4', 'w3', 'w5', 'w1', 'w6', 'w2'].forEach(id => {
                    const el = document.querySelector(`[data-id="${id}"]`);
                    if (el) wBank.appendChild(el);
                });
                // مسح اختيارات الفراغات
                document.querySelectorAll('.blank-question').forEach(item => {
                    item.querySelector('.blank-slot').textContent = '';
                    delete item.dataset.selected;
                    item.querySelectorAll('.choice-btn').forEach(b => b.classList.remove('active'));
                });
                // مسح المدخلات والراديو والقوائم
                document.querySelectorAll('input[type="text"]').forEach(inp => inp.value = '');
                document.querySelectorAll('input[type="radio"]').forEach(r => r.checked = false);
                document.querySelectorAll('select').forEach(s => s.selectedIndex = 0);
                if (selectedChip) {
                    selectedChip.classList.remove('selected-chip');
                    selectedChip = null;
                }
                clearFeedback();
            });
            // تشغيل تسجيل الإملاء حصراً (بدون أي speechSynthesis أو قراءة آلية)
            const listenBtn = document.getElementById('listen-imla-btn');
            const pickBtn = document.getElementById('pick-imla-btn');
            const fileInput = document.getElementById('imla-file-input');
            const imlaAudio = document.getElementById('imla-audio');
            const imlaStatus = document.getElementById('imla-status');
            let customAudioUrl = null;
            let defaultAudioMissing = false;
            function setDefaultSrcIfNeeded() {
                if (!customAudioUrl && !imlaAudio.getAttribute('src')) {
                    imlaAudio.src = './imla.mp3';
                }
            }
            listenBtn.addEventListener('click', async () => {
                if (!imlaAudio.paused) {
                    imlaAudio.pause();
                    listenBtn.textContent = 'استمع للإملاء';
                    imlaStatus.textContent = 'متوقف مؤقتًا';
                    return;
                }
                setDefaultSrcIfNeeded();
                if (defaultAudioMissing && !customAudioUrl) {
                    imlaStatus.textContent = 'لم يُعثر على ملف ./imla.mp3';
                    pickBtn.classList.remove('hidden');
                    return;
                }
                try {
                    imlaStatus.textContent = 'جارٍ التشغيل...';
                    await imlaAudio.play();
                    listenBtn.textContent = 'إيقاف مؤقت';
                } catch (_) {
                    if (!customAudioUrl) {
                        defaultAudioMissing = true;
                    }
                    imlaStatus.textContent = 'لم يُعثر على ملف ./imla.mp3';
                    pickBtn.classList.remove('hidden');
                }
            });
            pickBtn.addEventListener('click', () => fileInput.click());
            fileInput.addEventListener('change', () => {
                const file = fileInput.files && fileInput.files[0];
                if (!file) return;
                if (customAudioUrl) URL.revokeObjectURL(customAudioUrl);
                customAudioUrl = URL.createObjectURL(file);
                defaultAudioMissing = false;
                imlaAudio.src = customAudioUrl;
                imlaStatus.textContent = `تم اختيار: ${file.name}`;
                imlaAudio.play().then(() => {
                    listenBtn.textContent = 'إيقاف مؤقت';
                }).catch(() => {
                    imlaStatus.textContent = 'تعذر تشغيل الملف المختار';
                });
            });
           imlaAudio.addEventListener('ended', () => {
                listenBtn.textContent = 'استمع للإملاء';
                imlaStatus.textContent = 'انتهى التسجيل';
            });
            // تجربة المصادر المتاحة في المستودع بالترتيب
            const audioSources = ['./imla.mp3.m4a', './imla.m4a', './imla.mp3'];
            let sourceIndex = 0;
            imlaAudio.addEventListener('error', () => {
                if (customAudioUrl) {
                    imlaStatus.textContent = 'تعذر تشغيل الملف المختار';
                    return;
                }
                sourceIndex++;
                if (sourceIndex < audioSources.length) {
                    imlaAudio.src = audioSources[sourceIndex];
                    imlaAudio.load();
                } else {
                    defaultAudioMissing = true;
                    listenBtn.textContent = 'استمع للإملاء';
                    imlaStatus.innerHTML = 'لم يُعثر على ملف <bdi dir="ltr">./imla.mp3.m4a</bdi>';
                    pickBtn.classList.remove('hidden');
                }
            });
            // تعديل setDefaultSrcIfNeeded لاستخدام أول مصدر
            setDefaultSrcIfNeeded = function () {
                if (!customAudioUrl && !imlaAudio.getAttribute('src')) {
                    imlaAudio.src = audioSources[0];
                }
            };
            // تشغيل التهيئة
            initDraggables();
        })();
    </script>
</body>
</html>
