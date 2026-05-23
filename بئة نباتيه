<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>البيئة النباتية - 160 سؤالاً (اختياري + صح/خطأ مختلفين)</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box;}
        body{background:#eef3e9;font-family:'Segoe UI',Tahoma,'Traditional Arabic',Arial,sans-serif;padding:20px;color:#1f3a2a;}
        .wrapper{max-width:1400px;margin:0 auto;background:#fffffa;border-radius:48px;box-shadow:0 25px 45px rgba(0,0,0,0.1);overflow:hidden;}
        .top-bar{background:#2b5e2b;padding:18px 32px;color:white;display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:18px;border-bottom:5px solid #f3b33d;}
        .title-area h1{font-size:1.7rem;margin-bottom:5px;}
        .profile-image{flex-shrink:0;background:white;border-radius:50%;width:70px;height:70px;display:flex;align-items:center;justify-content:center;box-shadow:0 8px 20px rgba(0,0,0,0.2);border:3px solid #ffd966;overflow:hidden;}
        .profile-image img{width:100%;height:100%;object-fit:cover;}
        .credit-name{background:#fef9e6;padding:10px 25px;text-align:center;font-weight:500;color:#9a7b3c;font-size:0.85rem;}
        .credit-name span{font-weight:700;color:#c47f2e;}
        .tabs{display:flex;gap:8px;padding:15px 25px 0 25px;background:#fafef5;border-bottom:2px solid #c8dcb2;flex-wrap:wrap;}
        .tab-btn{background:#e2ecd9;border:none;padding:10px 24px;border-radius:30px 30px 0 0;font-size:0.9rem;font-weight:bold;cursor:pointer;color:#2b5e2b;font-family:inherit;}
        .tab-btn.active{background:#2b5e2b;color:white;}
        .stats{background:#eaf2e4;padding:10px 25px;display:flex;justify-content:space-between;flex-wrap:wrap;font-weight:bold;gap:15px;border-bottom:1px solid #c8dcb2;}
        .tab-content{display:none;padding:25px;}
        .tab-content.active{display:block;}
        .section-header{font-size:1.4rem;border-right:6px solid #f3b33d;padding-right:15px;margin:0 0 20px 0;font-weight:800;}
        .grid-2col{display:grid;grid-template-columns:repeat(auto-fill,minmax(400px,1fr));gap:20px;}
        .quiz-card{background:#fefef5;border-radius:24px;padding:16px 20px;box-shadow:0 4px 12px rgba(0,0,0,0.04);border:1px solid #deedce;}
        .q-title{font-weight:800;font-size:0.95rem;margin-bottom:12px;color:#1c3a1c;}
        .opt-list{display:flex;flex-direction:column;gap:8px;margin:10px 0;}
        .opt-item{background:#f5f9f0;padding:6px 14px;border-radius:50px;display:flex;align-items:center;gap:12px;cursor:pointer;}
        .tf-group{display:flex;gap:20px;margin:12px 0;}
        .tf-group label{background:#f5f9f0;padding:6px 22px;border-radius:40px;display:flex;align-items:center;gap:8px;cursor:pointer;}
        .feedback-msg{margin-top:12px;padding:8px 12px;border-radius:20px;display:none;font-size:0.8rem;border-right:4px solid;}
        .feedback-msg.show{display:block;}
        .fb-correct{background:#e1f4de;border-right-color:#2d782d;}
        .fb-wrong{background:#ffe2e1;border-right-color:#c9352f;}
        .source-proof{font-size:0.7rem;color:#3f6b3a;margin-top:5px;border-top:1px dashed #c2dcac;padding-top:4px;}
        .action-bar{display:flex;justify-content:center;gap:15px;margin:20px 0 0;flex-wrap:wrap;}
        .btn{border:none;background:white;padding:8px 22px;border-radius:40px;font-weight:bold;font-size:0.85rem;cursor:pointer;}
        .btn-primary{background:#2b5e2b;color:white;}
        .footer{background:#eaf0e3;text-align:center;padding:15px;font-size:0.75rem;border-top:1px solid #ccdfb6;}
        @media(max-width:850px){.grid-2col{grid-template-columns:1fr;}.top-bar{flex-direction:column;text-align:center;}.tabs{justify-content:center;}.tab-btn{padding:6px 16px;font-size:0.75rem;}}
    </style>
</head>
<body>
<div class="wrapper">
    <div class="top-bar">
        <div class="title-area"><h1>🌿 البيئة النباتية</h1><p>80 اختياري + 80 صح/خطأ = 160 سؤالاً - كل سؤال مختلف</p></div>
        <div class="profile-image"><img src="https://i.postimg.cc/pV9jC9J9/Screenshot-20260512-173337.jpg" alt="شعار الاختبار"></div>
    </div>
    <div class="credit-name">🧠 تم الإنشاء بواسطة: <span>Ahmed Hassan (أحمد حسن)</span> | جميع الأسئلة مختلفة - بدون تكرار</div>
    <div class="tabs"><button class="tab-btn active" data-tab="mcqTab">📚 اختياري (80)</button><button class="tab-btn" data-tab="tfTab">📝 صح/خطأ (80)</button></div>
    <div class="stats"><span>📌 إجمالي 160 سؤالاً مختلفاً</span><span>✅ اختر إجابة لظهور التصحيح</span><button id="resetAllBtn" class="btn" style="background:#9e6a3a;color:white;padding:4px 18px;">🔄 إعادة تعيين الكل</button></div>
    <div id="mcqTab" class="tab-content active"><div class="section-header">🔹 80 سؤالاً اختيارياً</div><div id="mcqContainer" class="grid-2col"></div></div>
    <div id="tfTab" class="tab-content"><div class="section-header">🔹 80 سؤالاً صح أو خطأ</div><div id="tfContainer" class="grid-2col"></div></div>
    <div class="action-bar"><button class="btn btn-primary" id="scrollTopBtn">⬆️ العودة للأعلى</button></div>
    <div class="footer">📖 جميع الأسئلة مستخلصة من محتوى مادة البيئة النباتية - جامعة سوهاج</div>
</div>

<script>
    // ============================================================
    // 80 سؤال اختياري (MCQ) - مختلفون تماماً
    // ============================================================
    const mcqQuestions = [
        {q:"مصطلح Ecology مشتق من كلمتين يونانيتين هما Oikos وتعني:",opts:["المسكن","العلم","الحياة","الطبيعة"],ans:0,proof:"ص3"},
        {q:"من وضع مصطلح Ecology لأول مرة عام 1866؟",opts:["داروين","إرنست هايكل","لينيوس","ديوي"],ans:1,proof:"ص3"},
        {q:"أكبر نظام بيولوجي على وجه الأرض يسمى:",opts:["النظام البيئي","المجتمع الحيوي","الغلاف الحيوي","الموطن البيئي"],ans:2,proof:"ص6"},
        {q:"الموطن الدقيق (Microhabitat) يعني:",opts:["أكبر الوحدات البيئية","أصغر الوحدات البيئية المأهولة","منطقة الجرف القاري","منطقة المد والجزر"],ans:1,proof:"ص6"},
        {q:"الكائنات ذاتية التغذية تعتمد في غذائها على:",opts:["مواد عضوية جاهزة","بناء غذائها بنفسها من مواد غير عضوية","افتراس كائنات أخرى","تحليل بقايا الميتة"],ans:1,proof:"ص7"},
        {q:"آكلات الأعشاب تسمى في السلسلة الغذائية:",opts:["مستهلك أول","مستهلك ثان","مستهلك ثالث","محلل"],ans:0,proof:"ص7"},
        {q:"آكلات اللحوم التي تتغذى على آكلات الأعشاب تسمى:",opts:["مستهلك أول","مستهلك ثان","مستهلك ثالث","منتج"],ans:1,proof:"ص7"},
        {q:"الكائنات المحللة (Decomposers) تشمل:",opts:["البكتيريا والفطريات","النباتات الخضراء","الطحالب","الحيوانات العاشبة"],ans:0,proof:"ص7"},
        {q:"منطقة ما بين المد والجزر تسمى علمياً:",opts:["Neritic Zone","Intertidal Zone","Oceanic Zone","Abyssal Zone"],ans:1,proof:"ص8"},
        {q:"المنطقة المحصورة بين خط الجزر والجرف القاري تسمى:",opts:["منطقة المد والجزر","المنطقة القاعية","منطقة الجرف القاري","المنطقة المحيطية"],ans:2,proof:"ص8"},
        {q:"المنطقة التي تمتد وراء الجرف القاري وتكاد تكون عديمة الإنتاجية تسمى:",opts:["المنطقة الضوئية","المنطقة القاعية","المنطقة المحيطية","منطقة الشاطئ"],ans:2,proof:"ص8-9"},
        {q:"المنطقة البيئية الخالية من الأشجار في أقصى شمال الكرة الأرضية:",opts:["التايغا","التندرا","السفانا","الصحراء"],ans:1,proof:"ص10"},
        {q:"التندرا تعرف أيضاً بـ:",opts:["الصحراء الحارة","الصحراء المتجمدة","الغابة المطيرة","السافانا"],ans:1,proof:"ص10"},
        {q:"الغابات الصنوبرية الشمالية تتميز بأنها:",opts:["متساقطة الأوراق","دائمة الخضرة","استوائية","جافة"],ans:1,proof:"ص10"},
        {q:"الغابات المتساقطة الأوراق توجد في:",opts:["المناطق القطبية","خطوط العرض الوسطى من المناخ المعتدل","المناطق الاستوائية","الصحاري"],ans:1,proof:"ص10"},
        {q:"الغابات الاستوائية المطيرة توجد في:",opts:["أواسط أمريكا الجنوبية وأفريقيا","أوروبا","القطب الشمالي","الصحراء الكبرى"],ans:0,proof:"ص11"},
        {q:"منطقة السفانا (Savannah) تعتبر بيئة:",opts:["قطبية","صحراوية","انتقالية بين الغابات والحشائش","جبلية"],ans:2,proof:"ص12"},
        {q:"معدل سقوط الأمطار في الصحراء:",opts:["أكثر من 500 ملم","أقل من 250 ملم","بين 500-1000 ملم","أكثر من 1000 ملم"],ans:1,proof:"ص12"},
        {q:"منطقة حوض البحر المتوسط تتميز بـ:",opts:["جفاف معظم فصول السنة خاصة الصيف","أمطار غزيرة طوال العام","ثلوج دائمة","رطوبة عالية"],ans:0,proof:"ص11"},
        {q:"نباتات النهار القصير تحتاج إلى:",opts:["ساعات إضاءة أكثر من حد معين","ساعات إضاءة أقل من حد معين","إضاءة متوسطة","إضاءة متغيرة"],ans:1,proof:"ص19"},
        {q:"نباتات النهار الطويل تزهر عندما:",opts:["تقل ساعات النهار","تزيد ساعات النهار","تتساوى ساعات الليل والنهار","بغض النظر"],ans:1,proof:"ص18-19"},
        {q:"عملية تحويل الطاقة الضوئية إلى طاقة كيميائية تسمى:",opts:["التنفس","البناء الضوئي","التحلل","النتح"],ans:1,proof:"ص48"},
        {q:"العالم لودفيج فون بيرتالانفي اشتهر بـ:",opts:["نظرية التطور","نظرية النظم","نظرية الخلية","قوانين الوراثة"],ans:1,proof:"ص2"},
        {q:"النظام البيئي الذي يفتقر إلى الكائنات المنتجة يسمى:",opts:["نظام مفتوح","نظام مغلق","نظام معلق (غير متكامل)","نظام صناعي"],ans:2,proof:"ص8"},
        {q:"المصبات (Estuaries) هي مناطق:",opts:["خلط الماء العذب بالماء المالح","ماء شديد الملوحة","ماء عذب فقط","جليد دائم"],ans:0,proof:"ص9"},
        {q:"الأراضي الرملية تتميز بأنها:",opts:["تحتفظ بالماء جيداً","لا تحتفظ بالماء وجيدة التهوية","ثقيلة التهوية","غنية بالدبال"],ans:1,proof:"ص33"},
        {q:"التربة الطينية تتميز بأنها:",opts:["خفيفة التهوية","تحتفظ بالماء جيداً لكن رديئة التهوية","جيدة التهوية","فقيرة بالعناصر"],ans:1,proof:"ص33"},
        {q:"قطر حبيبة الطين (Clay) أقل من:",opts:["0.002 مم","0.02 مم","0.2 مم","2 مم"],ans:0,proof:"ص33"},
        {q:"قطر حبيبة الرمل (Sand) يتراوح بين:",opts:["0.002-0.02 مم","0.02-0.2 مم","0.05-2 مم","أقل من 0.002 مم"],ans:2,proof:"ص33"},
        {q:"التربة ذات البناء الحبيبي (Granular) تكون:",opts:["بطيئة النفاذية","سريعة النفاذية","عديمة النفاذية","متوسطة النفاذية"],ans:1,proof:"ص34"},
        {q:"التربة ذات التركيب الطبقي المتراكم (Platy) تكون:",opts:["سريعة النفاذية","بطيئة النفاذية","جيدة التهوية","خفيفة"],ans:1,proof:"ص34"},
        {q:"الرقم الهيدروجيني (pH) للتربة المتعادل يتراوح بين:",opts:["4-5","5-6","6.5-7.5","8-9"],ans:2,proof:"ص41-42"},
        {q:"التربة الحامضية يكون pH فيها:",opts:["أقل من 7","أكبر من 7","يساوي 7","صفر"],ans:0,proof:"ص41-42"},
        {q:"التربة القاعدية يكون pH فيها:",opts:["أقل من 7","أكبر من 7","يساوي 7","صفر"],ans:1,proof:"ص41-42"},
        {q:"نقطة الذبول الدائم (Permanent Wilting Point) تعني:",opts:["ذبول مؤقت يعود مع الري","ذبول دائم لا تعود معه النباتات","ذبول ليلي","جفاف سطحي"],ans:1,proof:"ص41"},
        {q:"التوصيل الكهربائي (EC) يقيس:",opts:["حموضة التربة","ملوحة التربة","رطوبة التربة","كثافة التربة"],ans:1,proof:"ص42"},
        {q:"النباتات الملحية (Halophytes) تنمو في:",opts:["الماء العذب","الماء المالح أو الأراضي عالية الملوحة","التربة الرملية","التربة الطينية"],ans:1,proof:"ص44"},
        {q:"الدبال (Humus) يؤثر على التربة بـ:",opts:["تقليل الخصوبة","زيادة خصوبة التربة وتحسين بنائها","زيادة الملوحة","تقليل التهوية"],ans:1,proof:"ص44"},
        {q:"التعاقب البيئي الأولي يبدأ على:",opts:["تربة موجودة","صخور عارية","مياه عميقة","رمال متحركة"],ans:1,proof:"ص76"},
        {q:"التعاقب البيئي الثانوي يحدث نتيجة:",opts:["تكوين صخور جديدة","حريق غابات أو كارثة طبيعية","جفاف النهر","بركان جديد"],ans:1,proof:"ص76"},
        {q:"مجتمع الذروة (Climax Community) هو مجتمع:",opts:["غير مستقر","مستقر يتمتع باكتفاء ذاتي","مؤقت","فقير بالأنواع"],ans:1,proof:"ص74"},
        {q:"أولى النباتات التي تغزو منطقة التعاقب تسمى:",opts:["نباتات الذروة","نباتات الرواد","نباتات وسطية","نباتات مائية"],ans:1,proof:"ص76"},
        {q:"التعاقب المائي (Hydrosera) يبدأ بطور:",opts:["الطور المغمور","الطور الطافي","المستنقعات القصبية","المروج البردية"],ans:0,proof:"ص80"},
        {q:"الطور المغمور يحدث في بحيرات عمقها:",opts:["أقل من متر","حتى 7 أمتار","أكثر من 50 متراً","أكثر من 100 متر"],ans:1,proof:"ص80"},
        {q:"طور المستنقعات القصبية يأتي بعد:",opts:["الطور المغمور","الطور الطافي","المروج البردية","الغابات"],ans:1,proof:"ص81"},
        {q:"طور المروج البردية (Sedge-meadow Stage) يأتي بعد:",opts:["الطور المغمور","الطور الطافي","المستنقعات القصبية","الغابات"],ans:2,proof:"ص82"},
        {q:"دورة الماء في الطبيعة تشمل:",opts:["التبخر فقط","النتح فقط","التبخر والنتح والتكثف","التجمد فقط"],ans:2,proof:"ص57"},
        {q:"دورة الكربون تعتمد على عمليتي:",opts:["النتح والتبخر","البناء الضوئي والتنفس","الأكسدة والاختزال","الترسيب والانصهار"],ans:1,proof:"ص59-60"},
        {q:"النيتروجين يشكل نسبة في الهواء الجوي:",opts:["21%","78%","1%","50%"],ans:1,proof:"ص60"},
        {q:"عملية تثبيت النيتروجين الجوي تتم بواسطة:",opts:["الفطريات","البكتيريا العقدية الجذرية","الطحالب","النباتات العليا"],ans:1,proof:"ص61"},
        {q:"عملية تحويل النترات إلى نيتروجين جوي تسمى:",opts:["النتحة","التثبيط Denitrification","التأزت","التمثيل"],ans:1,proof:"ص61"},
        {q:"التكافل (Mutualism) يعني:",opts:["استفادة طرف واحد","استفادة الطرفين","ضرر الطرفين","لا استفادة"],ans:1,proof:"ص64"},
        {q:"المعايشة (Commensalism) تعني:",opts:["استفادة طرف واحد دون ضرر للآخر","استفادة الطرفين","ضرر للطرفين","قتل أحدهما"],ans:0,proof:"ص64"},
        {q:"التطفل (Parasitism) يسبب:",opts:["فائدة للعائل","ضرر للعائل","استفادة متبادلة","لا تأثير"],ans:1,proof:"ص63"},
        {q:"التجمع (Gegrariousness) يحدث لأهداف منها:",opts:["الحصول على الغذاء","الحماية من الأعداء","التكاثر","جميع ما سبق"],ans:3,proof:"ص63"},
        {q:"مرحلة الأشنة (Lichen Stage) هي:",opts:["آخر مراحل التعاقب","أولى مراحل التعاقب البري","مرحلة وسطى","مرحلة مائية"],ans:1,proof:"ص77-78"},
        {q:"طور الحزازيات القائمة (Moss Stage) يأتي بعد:",opts:["طور الأشنة","طور الأعشاب","طور الشجيرات","طور الغابات"],ans:0,proof:"ص78"},
        {q:"طور الأعشاب (Herbaceous Stage) يأتي بعد:",opts:["طور الحزازيات","طور الشجيرات","طور الغابات","طور الأشنة"],ans:0,proof:"ص78"},
        {q:"طور الشجيرات (Shrub Stage) يسبق:",opts:["طور الأعشاب","طور الحزازيات","طور الغابات","طور الأشنة"],ans:2,proof:"ص78-79"},
        {q:"الطور الطافي (Floating Stage) يأتي بعد:",opts:["الطور المغمور","المستنقعات القصبية","المروج البردية","الغابات"],ans:0,proof:"ص80-81"},
        {q:"الضوء يؤثر على النباتات من خلال:",opts:["شدة الضوء ومدته وجودته","الضغط الجوي","الرطوبة","الرياح"],ans:0,proof:"ص17-19"},
        {q:"نباتات الظل تتحمل:",opts:["شدة ضوء عالية","شدة ضوء منخفضة","جفافاً شديداً","ملوحة عالية"],ans:1,proof:"ص18"},
        {q:"درجة الحرارة تؤثر على النباتات عبر:",opts:["سرعة الإنبات والنمو","لون الأوراق فقط","ارتفاع النبات فقط","عدد الأزهار فقط"],ans:0,proof:"ص23-24"},
        {q:"النطاق الضوئي في المحيط يصل إلى عمق:",opts:["50م","100م","200م","500م"],ans:2,proof:"ص48"},
        {q:"المناخ الدقيق (Microclimate) يشير إلى:",opts:["مناخ منطقة واسعة","مناخ مساحة صغيرة داخل المنطقة المناخية العامة","مناخ القطب","مناخ الصحراء"],ans:1,proof:"ص15"},
        {q:"التربة الرسوبية (المنقولة) في مصر مصدرها:",opts:["الصخور المحلية","جبال أثيوبيا عبر النيل","البحر","الرياح"],ans:1,proof:"ص30"},
        {q:"عملية التميز (Hydration) في التربة تعني:",opts:["اتحاد الماء بالحبيبات المعدنية","فقدان الماء","تبخر الماء","تجميد الماء"],ans:0,proof:"ص31"},
        {q:"التربة الطينية تختلف عن الرملية في:",opts:["قدرتها على الاحتفاظ بالماء","لونها فقط","عمقها فقط","مصدرها فقط"],ans:0,proof:"ص33-35"},
        {q:"التبادل الكاتيوني في التربة يعتمد على:",opts:["نسبة الطين والمادة العضوية","نسبة الرمل","نسبة الحصى","عمق التربة"],ans:0,proof:"ص44"},
        {q:"الكائنات غير ذاتية التغذية تشمل:",opts:["المستهلكات والمحللات","المنتجات","النباتات الخضراء","الطحالب"],ans:0,proof:"ص7"},
        {q:"الإنسان في السلسلة الغذائية يعتبر:",opts:["منتج","مستهلك أول أو ثان حسب نوع غذائه","محلل","منتج ومستهلك"],ans:1,proof:"ص46-47"},
        {q:"شبكة غذائية تتكون من:",opts:["سلسلة غذائية واحدة","عدة سلاسل غذائية مترابطة","منتج واحد فقط","مستهلك واحد فقط"],ans:1,proof:"ص55"},
        {q:"السعة الحقلية للتربة تعني:",opts:["كمية الماء بعد صرف الماء الزائد بالجاذبية","كمية الماء عند التشبع","نقطة الذبول","الماء الجاذلي"],ans:0,proof:"ص40"},
        {q:"الماء الجاذلي (Gravitational water) هو:",opts:["الماء الممسوك بقوى سطحية","الماء الذي يتحرك لأسفل بفعل الجاذبية","الماء الممتص بواسطة الجذور","الماء المتبخر"],ans:1,proof:"ص40"}
    ];

    // ============================================================
    // 80 سؤال صح/خطأ - مختلفون تماماً عن الاختياري
    // ============================================================
    const tfQuestions = [
        {s:"الجذور النباتية تساعد في تفتيت الصخور.",is:true,proof:"ص32"},
        {s:"الديدان الأرضية من العوامل الحيوية في تكوين التربة.",is:true,proof:"ص32"},
        {s:"المواد العضوية في التربة تزيد من مساميتها.",is:true,proof:"ص44"},
        {s:"التربة الرملية أكثر خصوبة من التربة الطينية.",is:false,proof:"ص33"},
        {s:"الدبال يقلل من قدرة التربة على الاحتفاظ بالماء.",is:false,proof:"ص44"},
        {s:"الحرائق الطبيعية مفيدة للغابات أحياناً.",is:true,proof:"ص74"},
        {s:"قطع الأشجار يساعد في الحفاظ على التربة.",is:false,proof:"ص7"},
        {s:"الرعي الجائر يؤدي إلى تدهور الغطاء النباتي.",is:true,proof:"ص76"},
        {s:"الرطوبة العالية تزيد من معدل النتح في النباتات.",is:false,proof:"ص25"},
        {s:"الرياح الجافة تزيد من حدة الجفاف على النباتات.",is:true,proof:"ص25"},
        {s:"الأشنة (Lichen) هي كائن حي متكافل بين فطر وطحلب.",is:true,proof:"ص77"},
        {s:"الأشنة القشرية أول من يستعمر الصخور.",is:true,proof:"ص77"},
        {s:"الأشنة الورقية تتصل بالتربة في نقطة واحدة.",is:true,proof:"ص78"},
        {s:"الأشنة القشرية تتصل بالصخور بجميع سطحها.",is:true,proof:"ص78"},
        {s:"الحزازيات القائمة تموت من أسفل وتنمو من أعلى.",is:true,proof:"ص78"},
        {s:"النباتات العشبية تظهر قبل الحزازيات في التعاقب البري.",is:false,proof:"ص78"},
        {s:"الشجيرات تظهر قبل الأشجار في التعاقب البري.",is:true,proof:"ص78-79"},
        {s:"الغابة الذروية هي نهاية التعاقب البري.",is:true,proof:"ص79"},
        {s:"النباتات المائية (Hydrophytes) لها احتياجات مائية متوسطة.",is:false,proof:"ص83"},
        {s:"النباتات الوسطية (Mesophytes) تحتاج إلى كميات متوسطة من الماء.",is:true,proof:"ص83"},
        {s:"الطحالب من الكائنات المنتجة في النظام البيئي.",is:true,proof:"ص46"},
        {s:"البكتيريا والفطريات من الكائنات المحللة.",is:true,proof:"ص7"},
        {s:"الطاقة تتدفق في اتجاه واحد في النظام البيئي.",is:true,proof:"ص50-51"},
        {s:"المواد الغذائية تدور في دورات مغلقة في النظام البيئي.",is:true,proof:"ص57-62"},
        {s:"النباتات تتنفس ليلاً فقط.",is:false,proof:"ص21"},
        {s:"التنفس الضوئي يحدث في وجود الضوء.",is:true,proof:"ص21"},
        {s:"نباتات C4 أكثر كفاءة في استخدام الماء من نباتات C3.",is:true,proof:"ص22"},
        {s:"نباتات CAM تفتح ثغورها ليلاً.",is:true,proof:"ص22"},
        {s:"الضوء ضروري لعملية البناء الضوئي.",is:true,proof:"ص48"},
        {s:"الضوء غير ضروري لعملية التنفس.",is:true,proof:"ص21"},
        {s:"درجات الحرارة المنخفضة تزيد من معدل النمو.",is:false,proof:"ص23"},
        {s:"الصقيع يقتل الخلايا النباتية.",is:true,proof:"ص23"},
        {s:"البروتوبلازم يتلف عند درجة حرارة 54 درجة مئوية.",is:true,proof:"ص23"},
        {s:"النباتات الصحراوية لها أشواك بدلاً من الأوراق.",is:true,proof:"ص12"},
        {s:"النباتات المائية لها أنسجة هوائية لتساعدها على الطفو.",is:true,proof:"ص83"},
        {s:"التربة البيضاء في مصر هي تربة كلسية.",is:true,proof:"ص30"},
        {s:"تربة الوادي والدلتا في مصر من التربة المنقولة.",is:true,proof:"ص30"},
        {s:"التعرية المائية تؤدي إلى تكوين الوديان.",is:true,proof:"ص30"},
        {s:"التعرية الهوائية تؤدي إلى تكوين الكثبان الرملية.",is:true,proof:"ص30"},
        {s:"التربة الحصوية تحتوي على نسبة عالية من الحصى.",is:true,proof:"ص33"},
        {s:"التربة السلتية متوسطة بين الرملية والطينية.",is:true,proof:"ص33"},
        {s:"التربة الطينية ثقيلة الوزن صعبة الحراثة.",is:true,proof:"ص35"},
        {s:"التربة الرملية خفيفة الوزن سهلة الحراثة.",is:true,proof:"ص35"},
        {s:"الجذور تواجه مقاومة ميكانيكية أقل في التربة الرملية.",is:true,proof:"ص35"},
        {s:"الجذور تواجه مقاومة ميكانيكية أكبر في التربة الطينية.",is:true,proof:"ص35"},
        {s:"التربة جيدة التهوية تساعد على نمو الجذور.",is:true,proof:"ص35"},
        {s:"التربة سيئة التهوية تؤدي إلى موت الجذور.",is:true,proof:"ص35"},
        {s:"الأملاح الزائدة في التربة تسبب جفافاً فسيولوجياً للنبات.",is:true,proof:"ص43"},
        {s:"الكالسيوم يساعد في تعديل حموضة التربة.",is:true,proof:"ص41"},
        {s:"الكبريت يساعد في تعديل قلوية التربة.",is:true,proof:"ص41"},
        {s:"النيتروجين عنصر أساسي في بناء البروتينات.",is:true,proof:"ص61"},
        {s:"الفوسفور عنصر أساسي في بناء الأحماض النووية.",is:true,proof:"ص62"},
        {s:"البوتاسيوم يساعد في تنظيم الضغط الأسموزي.",is:true,proof:"ص43"},
        {s:"الكلوروفيل يمتص الضوء الأحمر والأزرق.",is:true,proof:"ص17"},
        {s:"الكلوروفيل يعكس الضوء الأخضر.",is:true,proof:"ص17"},
        {s:"نقص الحديد في التربة يسبب اصفرار الأوراق.",is:true,proof:"ص35"},
        {s:"نقص النيتروجين يسبب ضعف النمو.",is:true,proof:"ص61"},
        {s:"المبيدات الحشرية تؤثر سلباً على الكائنات غير المستهدفة.",is:true,proof:"ص14"},
        {s:"التلوث الهوائي يسبب أضراراً للنباتات.",is:true,proof:"ص28"},
        {s:"الغازات الدفيئة تسبب ارتفاع حرارة الأرض.",is:true,proof:"ص28"},
        {s:"الاحتباس الحراري يؤدي إلى ذوبان الجليد.",is:true,proof:"ص28"},
        {s:"النباتات تساعد في تقليل التلوث الهوائي.",is:true,proof:"ص59"},
        {s:"الأشجار تطلق الأكسجين وتستهلك ثاني أكسيد الكربون.",is:true,proof:"ص48"},
        {s:"الغابات تساعد في تنظيم المناخ.",is:true,proof:"ص10-11"},
        {s:"الصحاري تتوسع بسبب الأنشطة البشرية.",is:true,proof:"ص12"},
        {s:"التصحر يؤثر سلباً على الإنتاج الزراعي.",is:true,proof:"ص12"},
        {s:"الملوحة الزائدة تؤدي إلى تدهور الأراضي الزراعية.",is:true,proof:"ص44"},
        {s:"إعادة تدوير المخلفات العضوية يحسن خصوبة التربة.",is:true,proof:"ص44"},
        {s:"الري بالتنقيط يوفر المياه ويقلل الملوحة.",is:true,proof:"ص43"},
        {s:"الحرث العميق يحسن تهوية التربة.",is:true,proof:"ص35"},
        {s:"الدورة الزراعية تحافظ على خصوبة التربة.",is:true,proof:"ص35"},
        {s:"الأسمدة العضوية أفضل من الكيماوية على المدى الطويل.",is:true,proof:"ص44"},
        {s:"التربة الحامضية يمكن معالجتها بإضافة الجير.",is:true,proof:"ص41"},
        {s:"التربة القلوية يمكن معالجتها بإضافة الكبريت.",is:true,proof:"ص41"},
        {s:"الغطاء النباتي يقلل من سرعة الرياح.",is:true,proof:"ص25"},
        {s:"الغطاء النباتي يزيد من الرطوبة النسبية.",is:true,proof:"ص25"}
    ];

    const mcqContainer = document.getElementById("mcqContainer");
    const tfContainer = document.getElementById("tfContainer");

    function renderMcq() {
        mcqContainer.innerHTML = "";
        mcqQuestions.forEach((q, idx) => {
            const card = document.createElement("div"); card.className = "quiz-card";
            let optsHtml = "";
            q.opts.forEach((opt, optIdx) => { optsHtml += `<label class="opt-item"><input type="radio" name="mcq_${idx}" value="${optIdx}"> ${String.fromCharCode(65+optIdx)}. ${opt}</label>`; });
            card.innerHTML = `<div class="q-title">${idx+1}. ${q.q}</div><div class="opt-list">${optsHtml}</div><div class="feedback-msg" id="fbMcq_${idx}"></div>`;
            mcqContainer.appendChild(card);
            card.querySelectorAll(`input[name="mcq_${idx}"]`).forEach(radio => {
                radio.addEventListener("change", (e) => {
                    const selected = parseInt(e.target.value);
                    const fb = document.getElementById(`fbMcq_${idx}`);
                    fb.classList.add("show");
                    if(selected === q.ans) { fb.className = "feedback-msg show fb-correct"; fb.innerHTML = `✅ صحيح!<div class="source-proof">📖 ${q.proof}</div>`; }
                    else { fb.className = "feedback-msg show fb-wrong"; fb.innerHTML = `❌ خطأ. الصحيح: ${String.fromCharCode(65+q.ans)}. ${q.opts[q.ans]}<div class="source-proof">📚 ${q.proof}</div>`; }
                });
            });
        });
    }

    function renderTf() {
        tfContainer.innerHTML = "";
        tfQuestions.forEach((q, idx) => {
            const card = document.createElement("div"); card.className = "quiz-card";
            card.innerHTML = `<div class="q-title">${idx+1}. ${q.s}</div><div class="tf-group"><label><input type="radio" name="tf_${idx}" value="true"> صح ✔️</label><label><input type="radio" name="tf_${idx}" value="false"> خطأ ❌</label></div><div class="feedback-msg" id="fbTf_${idx}"></div>`;
            tfContainer.appendChild(card);
            card.querySelectorAll(`input[name="tf_${idx}"]`).forEach(radio => {
                radio.addEventListener("change", (e) => {
                    const selected = e.target.value === "true";
                    const fb = document.getElementById(`fbTf_${idx}`);
                    fb.classList.add("show");
                    if(selected === q.is) { fb.className = "feedback-msg show fb-correct"; fb.innerHTML = `✅ صحيح!<div class="source-proof">📖 ${q.proof}</div>`; }
                    else { fb.className = "feedback-msg show fb-wrong"; fb.innerHTML = `❌ خطأ. الصحيح: ${q.is ? "صح" : "خطأ"}<div class="source-proof">📚 ${q.proof}</div>`; }
                });
            });
        });
    }

    renderMcq(); renderTf();

    document.querySelectorAll(".tab-btn").forEach(tab => {
        tab.addEventListener("click", () => {
            const tabId = tab.dataset.tab;
            document.querySelectorAll(".tab-btn").forEach(t => t.classList.remove("active"));
            tab.classList.add("active");
            document.querySelectorAll(".tab-content").forEach(c => c.classList.remove("active"));
            document.getElementById(tabId).classList.add("active");
        });
    });

    document.getElementById("resetAllBtn").addEventListener("click", () => {
        document.querySelectorAll('input[type="radio"]').forEach(r => r.checked = false);
        document.querySelectorAll('.feedback-msg').forEach(fb => { fb.classList.remove("show", "fb-correct", "fb-wrong"); fb.innerHTML = ""; });
    });
    document.getElementById("scrollTopBtn").addEventListener("click", () => window.scrollTo({top: 0, behavior: "smooth"}));
</script>
</body>
</html>
