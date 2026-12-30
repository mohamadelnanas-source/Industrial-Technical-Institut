# Industrial-Technical-Institut<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>البوابة الإلكترونية للمعهد</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body { 
            background: linear-gradient(135deg, #e0eafc 0%, #cfdef3 100%);
            min-height: 100vh;
            margin: 0;
            padding: 30px 20px; 
            text-align: center; 
        }
        .header-box {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
            max-width: 500px;
            margin: 0 auto 30px auto;
        }
        h1 { color: #1a365d; margin: 0 0 10px 0; }
        p { color: #4a5568; margin: 0; }
        
        .action-links {
            display: flex;
            flex-direction: column;
            gap: 10px;
            max-width: 400px;
            margin: 0 auto 30px auto;
        }
        .link-btn {
            padding: 12px;
            border-radius: 10px;
            text-decoration: none;
            color: white;
            font-weight: bold;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            display: inline-block;
            cursor: pointer;
            border: none;
            font-size: 16px;
        }
        .pay-btn { background-color: #e67e22; }
        .apply-btn { background-color: #2980b9; }

        .section-box {
            background: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
            max-width: 500px;
            margin: 20px auto;
            text-align: center;
        }

        h3 { color: #2c3e50; margin-top: 0; }
        
        .btn-group { 
            display: flex; 
            flex-direction: column; 
            gap: 12px; 
            max-width: 400px; 
            margin: 20px auto; 
        }
        button { 
            padding: 14px; 
            font-size: 16px; 
            border: none; 
            border-radius: 12px; 
            background: #f8f9fa;
            color: #2d3748;
            cursor: pointer; 
            transition: all 0.3s ease; 
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            border-right: 5px solid #319795;
            text-align: right;
        }
        button:hover { 
            background-color: #319795;
            color: white;
            transform: translateY(-2px);
        }
        #action-btn { 
            background-color: #2f855a; 
            color: white;
            border-right-color: #22543d;
            text-align: center;
        }
        #action-btn:hover { background-color: #38a169; }
        
        #courses-result, #apply-form-container { 
            margin-top: 30px; 
            padding: 25px; 
            border-radius: 15px; 
            background: white; 
            box-shadow: 0 10px 25px rgba(0,0,0,0.1); 
            display: inline-block; 
            text-align: right; 
            min-width: 300px;
            max-width: 500px;
            width: 90%;
        }
        ul {
            padding-right: 20px;
            color: #2d3748;
            font-size: 16px;
            line-height: 1.8;
        }

        /* تنسيق فورم التقديم */
        .form-group {
            margin-bottom: 15px;
            text-align: right;
        }
        .form-group label {
            display: block;
            margin-bottom: 5px;
            color: #2c3e50;
            font-weight: bold;
        }
        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 14px;
        }
        .submit-btn {
            background-color: #27ae60;
            color: white;
            padding: 12px;
            border: none;
            border-radius: 8px;
            width: 100%;
            font-size: 16px;
            cursor: pointer;
            margin-top: 10px;
        }
        .submit-btn:hover { background-color: #2ecc71; }
    </style>
</head>
<body>

    <div class="header-box">
        <h1>معهد التكنولوجيا التطبيقية</h1>
        <p>نظام التقديم، الدفع الإلكتروني، والاستعلام عن المواد الدراسية</p>
    </div>

    <div class="action-links">
        <button class="link-btn pay-btn" onclick="openPayment()">توجه إلى بوابة الدفع الإلكتروني</button>
        <button class="link-btn apply-btn" onclick="openApplyForm()">فتح استمارة التقديم والالتحاق</button>
    </div>

    <!-- فورم التقديم (مخفي افتراضياً) -->
    <div id="apply-form-container" style="display:none;">
        <h3>استمارة التقديم والالتحاق</h3>
        <form onsubmit="handleApply(event)">
            <div class="form-group">
                <label>الاسم الكامل:</label>
                <input type="text" required placeholder="اكتب اسمك الثلاثي">
            </div>
            <div class="form-group">
                <label>الرقم القومي:</label>
                <input type="text" required placeholder="أدخل الرقم القومي">
            </div>
            <div class="form-group">
                <label>التخصص المختار:</label>
                <select id="form-program">
                    <option value="التبريد والتكييف">التبريد والتكييف</option>
                    <option value="الإلكترونيات">الإلكترونيات</option>
                    <option value="الميكانيكا">الميكانيكا</option>
                    <option value="شبكات القوة">شبكات القوة</option>
                    <option value="الآلات والمعدات">الآلات والمعدات</option>
                </select>
            </div>
            <div class="form-group">
                <label>المؤهل السابق:</label>
                <input type="text" required placeholder="مثال: دبلوم فني صناعي">
            </div>
            <button type="submit" class="submit-btn">إرسال طلب التقديم</button>
        </form>
    </div>

    <div id="programs-container" class="section-box">
        <h3>1. اختر التخصص الدراسي:</h3>
        <div class="btn-group">
            <button onclick="selectProgram('ac', 'التبريد والتكييف')">التبريد والتكييف</button>
            <button onclick="selectProgram('electronics', 'الإلكترونيات')">الإلكترونيات</button>
            <button onclick="selectProgram('mechanics', 'الميكانيكا')">الميكانيكا</button>
            <button onclick="selectProgram('power', 'شبكات القوة')">شبكات القوة</button>
            <button onclick="selectProgram('machines', 'الآلات والمعدات')">الآلات والمعدات</button>
        </div>
    </div>

    <div id="years-container" class="section-box" style="display:none;">
        <h3>2. اختر الفرقة الدراسية:</h3>
        <div class="btn-group">
            <button onclick="selectYear('first', 'الفرقة الأولى')">الفرقة الأولى</button>
            <button onclick="selectYear('second', 'الفرقة الثانية')">الفرقة الثانية</button>
            <button onclick="selectYear('third', 'الفرقة الثالثة')">الفرقة الثالثة</button>
        </div>
    </div>

    <div id="terms-container" class="section-box" style="display:none;">
        <h3>3. اختر الفصل الدراسي:</h3>
        <div class="btn-group">
            <button onclick="selectTerm('term1', 'الترم الأول')">الترم الأول</button>
            <button onclick="selectTerm('term2', 'الترم الثاني')">الترم الثاني</button>
        </div>
    </div>

    <div id="action-container" style="display:none;">
        <br>
        <button id="action-btn" onclick="showCourses()">عرض المواد الدراسية</button>
    </div>

    <div id="courses-result" style="display:none;"></div>

    <script>
        let selectedProgram = { id: '', name: '' };
        let selectedYear = { id: '', name: '' };
        let selectedTerm = { id: '', name: '' };

        const coursesData = {
            'ac_first_term1': ['ديناميكا حرارية 1', 'رسم هندسي وتبريد', 'قياسات وتجهيزات'],
            'ac_first_term2': ['انتقال حرارة', 'كهرباء صناعية وتبريد', 'لغة إنجليزية'],
            'ac_second_term1': ['دوارات تبريد متقدمة', 'تحكم آلي في التبريد', 'ضاغطات ومكثفات'],
            'ac_second_term2': ['صيانة أجهزة التبريد', 'تكييف هواء مركزي', 'مشروع تخرج'],
            'ac_third_term1': ['تصميم نظم التبريد', 'طاقة شمسية وتبريد', 'اقتصاديات صيانة'],
            'ac_third_term2': ['التبريد التجاري العميق', 'التحكم الرقمي (BMS)', 'مشروع التخرج النهائي'],

            'electronics_first_term1': ['دوائر منطقية', 'دوائر كهربائية 1', 'برمجة C++'],
            'electronics_first_term2': ['إلكترونيات صناعية', 'أجهزة قياس إلكترونية', 'رسم إلكتروني'],
            'electronics_second_term1': ['متحكمات دقيقة (PLC)', 'اتصالات رقمية', 'أنظمة تحكم'],
            'electronics_second_term2': ['إلكترونيات القوى', 'صيانة الأنظمة الإلكترونية', 'مشروع تخرج'],
            'electronics_third_term1': ['تطبيقات الميكروكونترولر', 'شبكات الحاسب الصناعية', 'الذكاء الاصطناعي التطبيقي'],
            'electronics_third_term2': ['أنظمة الرؤية بالحاسب', 'الطاقة المتجددة والتحكم', 'مشروع التخرج النهائي'],

            'mechanics_first_term1': ['ميكانيكا تطبيقية', 'خواص مواد', 'ورش ميكانيكية'],
            'mechanics_second_term1': ['تصميم أجزاء الماكينات', 'خراطة وتفريز CNC', 'مقاومة مواد'],
            'mechanics_third_term1': ['ميكاترونيكس', 'اهتزازات ميكانيكية', 'إدارة الجودة'],

            'power_first_term1': ['دوائر تيار مستمر', 'سلامة مهنية', 'رسم فني'],
            'power_second_term1': ['محطات توليد القوى', 'جهد عالي', 'تحكم كهربائي'],
            'power_third_term1': ['الشبكات الذكية (Smart Grids)', 'اقتصاديات الطاقة', 'حماية النظم الكهربائية'],

            'machines_first_term1': ['أساسيات الآلات', 'رسم هندسي ميكانيكي', 'معادن وسباكة'],
            'machines_second_term1': ['تفكيك وتجميع الآلات', 'تشخيص الأعطال', 'هيدروليكا متقدمة'],
            'machines_third_term1': ['تشخيص أعطال متقدم', 'توازن الآلات ميكانيكياً', 'نظام إدارة الصيانة CMMS']
        };

        function openPayment() {
            alert("جارٍ التوجيه إلى بوابة الدفع الإلكتروني الآمنة...");
        }

        function openApplyForm() {
            const formContainer = document.getElementById('apply-form-container');
            formContainer.style.display = formContainer.style.display === 'inline-block' ? 'none' : 'inline-block';
        }

        function handleApply(event) {
            event.preventDefault();
            alert("تم إرسال طلب الالتحاق بنجاح! سيتم التواصل معك.");
            document.getElementById('apply-form-container').style.display = 'none';
        }

        function selectProgram(id, name) {
            selectedProgram = { id, name };
            document.getElementById('years-container').style.display = 'block';
            resetResult();
        }

        function selectYear(id, name) {
            selectedYear = { id, name };
            document.getElementById('terms-container').style.display = 'block';
            resetResult();
        }

        function selectTerm(id, name) {
            selectedTerm = { id, name };
            document.getElementById('action-container').style.display = 'block';
            resetResult();
        }

        function resetResult() {
            document.getElementById('courses-result').style.display = 'none';
        }

        function showCourses() {
            const key = ${selectedProgram.id}_${selectedYear.id}_${selectedTerm.id};
            const courses = coursesData[key] || ['مادة تخصصية عامة', 'تدريب عملي', 'مشروع تطبيقي'];
            
            let html = <h4>مواد ${selectedProgram.name} - ${selectedYear.name} (${selectedTerm.name}):</h4><ul>;
            courses.forEach(course => {
                html += <li>${course}</li>;
            });
            html += </ul>;
            
            const resultDiv = document.getElementById('courses-result');
            resultDiv.innerHTML = html;
            resultDiv.style.display = 'inline-block';
        }
    </script>

</body>
</html>
