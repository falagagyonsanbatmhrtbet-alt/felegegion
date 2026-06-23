<!DOCTYPE html>
<html lang="am">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>የአዲስ ተማሪዎች መመዝገቢያ ፖርታል</title>
    <style>
        :root {
            --primary: #1e3a8a;
            --primary-light: #eff6ff;
            --secondary: #475569;
            --text-main: #1e293b;
            --text-muted: #64748b;
            --border: #cbd5e1;
            --surface: #ffffff;
            --background: #f1f5f9;
            --success: #0d9488;
            --warning: #b45309;
            --warning-light: #fef3c7;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: 'Segoe UI', system-ui, sans-serif; background-color: var(--background); color: var(--text-main); padding: 40px 20px; }
        .container { max-width: 900px; margin: 0 auto; background: var(--surface); border-radius: 12px; box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05); overflow: hidden; }
        .institution-header { background: linear-gradient(135deg, #1e3a8a 0%, #0f172a 100%); color: white; text-align: center; padding: 40px 20px; border-bottom: 4px solid var(--success); }
        .institution-header h1 { font-size: 24px; font-weight: 700; margin-bottom: 8px; }
        .institution-header p { color: #93c5fd; font-size: 16px; }
        .form-body { padding: 40px; }
        .photo-management-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 30px; margin-bottom: 40px; background: var(--primary-light); padding: 24px; border-radius: 8px; border: 1px dashed #bfdbfe; }
        .upload-card { display: flex; flex-direction: column; align-items: center; background: var(--surface); padding: 20px; border-radius: 6px; border: 1px solid var(--border); text-align: center; }
        .section-header { display: flex; align-items: center; margin: 35px 0 20px 0; padding-bottom: 8px; border-bottom: 2px solid #e2e8f0; color: var(--primary); font-size: 18px; font-weight: 700; }
        .section-header span { background: var(--primary); color: white; width: 28px; height: 28px; display: inline-flex; align-items: center; justify-content: center; border-radius: 50%; font-size: 14px; margin-right: 10px; }
        .form-grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; margin-bottom: 20px; }
        .form-grid-2 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; margin-bottom: 20px; }
        .field-group { display: flex; flex-direction: column; }
        .field-group.span-2 { grid-column: span 2; }
        label { font-size: 14px; font-weight: 600; color: var(--secondary); margin-bottom: 6px; }
        input[type="text"], input[type="number"], input[type="tel"], input[type="date"], select { padding: 10px 14px; border: 1px solid var(--border); border-radius: 6px; font-size: 14px; }
        input:focus, select:focus { outline: none; border-color: var(--primary); box-shadow: 0 0 0 3px rgba(30, 58, 138, 0.15); }
        .matrix-container { background: #f8fafc; padding: 20px; border-radius: 8px; border: 1px solid #e2e8f0; }
        .matrix-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-top: 10px; }
        .matrix-item { display: flex; align-items: center; padding: 10px; background: var(--surface); border: 1px solid var(--border); border-radius: 6px; cursor: pointer; }
        .matrix-item input { margin-right: 8px; }
        .alert-box { display: flex; align-items: flex-start; background-color: var(--warning-light); border-left: 4px solid var(--warning); padding: 16px; border-radius: 4px; margin: 30px 0; color: var(--warning); font-size: 14px; }
        .btn-submit { display: block; width: 100%; background-color: var(--success); color: white; border: none; border-radius: 6px; padding: 16px; font-size: 16px; font-weight: 700; cursor: pointer; }
        .btn-submit:disabled { background-color: var(--text-muted); cursor: not-allowed; }
        @media (max-width: 768px) { .form-grid-3, .form-grid-2, .photo-management-grid { grid-template-columns: 1fr; } .field-group.span-2 { grid-column: span 1; } .matrix-grid { grid-template-columns: repeat(2, 1fr); } }
    </style>
</head>
<body>

<div class="container">
    <header class="institution-header">
        <h1>በኢትዮጵያ ኦርቶዶክስ ተዋሕዶ ቤተ ክርስቲያን</h1>
        <p>የአዲስ ተማሪዎች መመዝገቢያ ቅጽ</p>
    </header>

    <form class="form-body" id="registrationForm">
        <div class="form-grid-3">
            <div class="field-group"><label>ሀገረ ስብከት</label><input type="text" id="diocese"></div>
            <div class="field-group"><label>ወረዳ / ክፍለ ከተማ</label><input type="text" id="subcity"></div>
            <div class="field-group"><label>ደብር / ሰንበት ትምህርት ቤት</label><input type="text" id="sunday_school"></div>
        </div>

        <div class="photo-management-grid">
            <div class="upload-card">
                <label style="margin-bottom: 8px;">የተማሪ ፎቶ (Student Profile) *</label>
                <input type="file" id="student_photo" accept="image/*" required>
            </div>
            <div class="upload-card">
                <label style="margin-bottom: 8px;">የተጠሪ ፎቶ (Guardian Profile) *</label>
                <input type="file" id="guardian_photo" accept="image/*" required>
            </div>
        </div>

        <h3 class="section-header"><span>፩</span> የተማሪ መረጃ (Personal Profile)</h3>
        <div class="form-grid-3">
            <div class="field-group"><label>ስም (First Name) *</label><input type="text" id="fname" required></div>
            <div class="field-group"><label>የአባት ስም (Father's Name) *</label><input type="text" id="mname" required></div>
            <div class="field-group"><label>የአያት ስም (Grandfather's Name) *</label><input type="text" id="lname" required></div>
        </div>
        <div class="form-grid-3">
            <div class="field-group"><label>የትውልድ ቀን</label><input type="date" id="dob"></div>
            <div class="field-group"><label>ዕድሜ</label><input type="number" id="age" min="1"></div>
            <div class="field-group"><label>የክርስትና ስም</label><input type="text" id="c_name"></div>
        </div>
        <div class="form-grid-2">
            <div class="field-group"><label>የንስሐ አባት ስም</label><input type="text" id="confessor"></div>
            <div class="field-group"><label>የተማሪ ስልክ ቁጥር</label><input type="tel" id="s_phone"></div>
        </div>
        <div class="form-grid-2">
            <div class="field-group"><label>የመኖሪያ አድራሻ</label><input type="text" id="addr"></div>
            <div class="field-group"><label>የአጠቃላይ ትምህርት ደረጃ</label><input type="text" id="acad_level"></div>
        </div>

        <h3 class="section-header"><span>፪</span> የተጠሪ / የቤተሰብ መረጃ (Guardian Information)</h3>
        <div class="form-grid-2">
            <div class="field-group span-2"><label>የተጠሪ ሙሉ ስም *</label><input type="text" id="g_name" required></div>
            <div class="field-group">
                <label>ዝምድና *</label>
                <select id="rel" required>
                    <option value="" disabled selected>ይምረጡ...</option>
                    <option value="አባት">አባት</option>
                    <option value="እናት">እናት</option>
                    <option value="ወንድም">ወንድም</option>
                    <option value="እህት">እህት</option>
                    <option value="ሌላ">ሌላ</option>
                </select>
            </div>
        </div>
        <div class="form-grid-3">
            <div class="field-group"><label>ወረዳ</label><input type="text" id="g_wereda"></div>
            <div class="field-group"><label>የቤት ቁጥር</label><input type="text" id="g_house"></div>
            <div class="field-group"><label>የተጠሪ ስልክ ቁጥር *</label><input type="tel" id="g_phone" required></div>
        </div>

        <h3 class="section-header"><span>፫</span> ተጨማሪ መረጃና የምደባ ክፍል</h3>
        <div class="form-grid-2" style="margin-bottom: 25px;">
            <div class="field-group"><label>የተመዘገቡበት ቀን</label><input type="date" id="reg_date"></div>
        </div>

        <div class="matrix-container">
            <label style="color: var(--primary); font-weight: 700;">የሚማሩበት ክፍል (Assigned Class)</label>
            <div class="matrix-grid">
                <label class="matrix-item"><input type="radio" name="target_class" value="1ኛ ክፍል"> 1ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="2ኛ ክፍል"> 2ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="3ኛ ክፍል"> 3ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="4ኛ ክፍል"> 4ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="5ኛ ክፍል"> 5ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="6ኛ ክፍል"> 6ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="7ኛ ክፍል"> 7ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="8ኛ ክፍል"> 8ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="9ኛ ክፍል"> 9ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="10ኛ ክፍል"> 10ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="11ኛ ክፍል"> 11ኛ ክፍል</label>
                <label class="matrix-item"><input type="radio" name="target_class" value="12ኛ ክፍል"> 12ኛ ክፍል</label>
            </div>
        </div>

        <div class="alert-box">
            <strong>ማሳሰቢያ፦</strong> የተማሪው/ዋ እና የተጠሪው ፎቶ ግዴታ አብሮ መያያዝ አለበት።
        </div>

        <button type="submit" class="btn-submit" id="submitBtn">መረጃውን መዝግብ (Submit)</button>
    </form>
</div>

<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-app.js";
  import { getAnalytics } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-analytics.js";
  import { getFirestore, collection, addDoc, serverTimestamp } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-firestore.js";
  import { getStorage, ref, uploadBytes, getDownloadURL } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-storage.js";

  const firebaseConfig = {
    apiKey: "AIzaSyDsLHkAbdPkOVynH4_NBUvAhwzt2qHpsEA",
    authDomain: "registered-40668.firebaseapp.com",
    projectId: "registered-40668",
    storageBucket: "registered-40668.firebasestorage.app",
    messagingSenderId: "35012000033",
    appId: "1:35012000033:web:d50d21de90077b06776660",
    measurementId: "G-HHRL00TBQ3"
  };

  const app = initializeApp(firebaseConfig);
  const analytics = getAnalytics(app);
  const db = getFirestore(app);
  const storage = getStorage(app);

  document.getElementById('registrationForm').addEventListener('submit', async (e) => {
      e.preventDefault();
      const submitBtn = document.getElementById('submitBtn');
      submitBtn.disabled = true;
      submitBtn.innerText = "እባክዎ ይጠብቁ (Uploading)...";

      try {
          const studentPhotoFile = document.getElementById('student_photo').files[0];
          const guardianPhotoFile = document.getElementById('guardian_photo').files[0];
          
          let studentPhotoUrl = "";
          let guardianPhotoUrl = "";

          // Upload student image
          if (studentPhotoFile) {
              const studentRef = ref(storage, `students/${Date.now()}_${studentPhotoFile.name}`);
              const snapshot = await uploadBytes(studentRef, studentPhotoFile);
              studentPhotoUrl = await getDownloadURL(snapshot.ref);
          }

          // Upload guardian image
          if (guardianPhotoFile) {
              const guardianRef = ref(storage, `guardians/${Date.now()}_${guardianPhotoFile.name}`);
              const snapshot = await uploadBytes(guardianRef, guardianPhotoFile);
              guardianPhotoUrl = await getDownloadURL(snapshot.ref);
          }

          // Fetch Selected radio entry
          const targetClassElement = document.querySelector('input[name="target_class"]:checked');
          const selectedClass = targetClassElement ? targetClassElement.value : "";

          // Build object schema payload
          const formData = {
              diocese: document.getElementById('diocese').value,
              subcity: document.getElementById('subcity').value,
              sundaySchool: document.getElementById('sunday_school').value,
              firstName: document.getElementById('fname').value,
              fatherName: document.getElementById('mname').value,
              grandfatherName: document.getElementById('lname').value,
              dateOfBirth: document.getElementById('dob').value,
              age: document.getElementById('age').value,
              christianName: document.getElementById('c_name').value,
              confessorFather: document.getElementById('confessor').value,
              studentPhone: document.getElementById('s_phone').value,
              address: document.getElementById('addr').value,
              academicLevel: document.getElementById('acad_level').value,
              guardianName: document.getElementById('g_name').value,
              relationship: document.getElementById('rel').value,
              guardianWereda: document.getElementById('g_wereda').value,
              guardianHouse: document.getElementById('g_house').value,
              guardianPhone: document.getElementById('g_phone').value,
              registrationDate: document.getElementById('reg_date').value,
              assignedClass: selectedClass,
              studentPhoto: studentPhotoUrl,
              guardianPhoto: guardianPhotoUrl,
              createdAt: serverTimestamp()
          };

          await addDoc(collection(db, "registrations"), formData);
          alert("ምዝገባው በተሳካ ሁኔታ ተጠናቋል! (Registration Successful)");
          document.getElementById('registrationForm').reset();
      } catch (error) {
          console.error("Error writing document: ", error);
          alert("ስህተት አጋጥሟል፣ እባክዎ እንደገና ይሞክሩ።");
      } finally {
          submitBtn.disabled = false;
          submitBtn.innerText = "መረጃውን መዝግብ (Submit)";
      }
  });
</script>
</body>
</html>
admin 
