<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>New Student Registration Form</title>
    <style>
        :root {
            --primary-color: #2c3e50;
            --border-color: #bdc3c7;
            --bg-color: #f8f9fa;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .form-container {
            background-color: #ffffff;
            width: 100%;
            max-width: 850px;
            padding: 40px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            border-radius: 8px;
            box-sizing: border-box;
        }

        /* Header Layout matching the original document structure */
        .header-section {
            text-align: center;
            margin-bottom: 30px;
            position: relative;
        }

        .header-main-title {
            font-size: 1.4rem;
            font-weight: bold;
            margin-bottom: 20px;
            color: var(--primary-color);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .top-meta-grid {
            display: grid;
            grid-template-columns: 150px 1fr 150px;
            gap: 15px;
            align-items: center;
            margin-bottom: 30px;
        }

        .photo-box {
            border: 2px dashed var(--border-color);
            height: 160px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-size: 0.85rem;
            background-color: #fafafa;
            text-align: center;
            padding: 5px;
            cursor: pointer;
            position: relative;
        }

        .photo-box input[type="file"] {
            position: absolute;
            width: 100%;
            height: 100%;
            opacity: 0;
            cursor: pointer;
        }

        .photo-preview {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: none;
        }

        .header-inputs {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .header-row {
            display: flex;
            align-items: center;
            gap: 10px;
            justify-content: center;
        }

        .header-row label {
            font-weight: bold;
            white-space: nowrap;
        }

        .header-row input[type="text"] {
            border: none;
            border-bottom: 1px dashed var(--border-color);
            padding: 2px;
            text-align: center;
            width: 200px;
            background: transparent;
        }

        /* Form Sections */
        .section-title {
            font-size: 1.1rem;
            font-weight: bold;
            border-bottom: 2px solid var(--primary-color);
            padding-bottom: 5px;
            margin-top: 35px;
            margin-bottom: 20px;
            color: var(--primary-color);
            display: flex;
            align-items: center;
            gap: 8px;
            text-transform: uppercase;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(12, 1fr);
            gap: 15px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        /* Column Span Helpers */
        .col-3 { grid-column: span 3; }
        .col-4 { grid-column: span 4; }
        .col-2 { grid-column: span 2; }
        .col-6 { grid-column: span 6; }
        .col-12 { grid-column: span 12; }

        label {
            font-size: 0.85rem;
            font-weight: 600;
            color: #34495e;
        }

        input[type="text"], input[type="tel"], input[type="number"], select, input[type="date"] {
            width: 100%;
            padding: 8px 12px;
            border: 1px solid var(--border-color);
            border-radius: 4px;
            box-sizing: border-box;
            font-size: 0.95rem;
        }

        input:focus, select:focus {
            outline: none;
            border-color: #3498db;
            box-shadow: 0 0 5px rgba(52, 152, 219, 0.3);
        }

        /* Grade Checkboxes Grid */
        .grade-container {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 10px;
            background: #fdfdfd;
            padding: 15px;
            border: 1px solid var(--border-color);
            border-radius: 4px;
        }

        .grade-option {
            display: flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
            font-weight: normal;
        }

        .grade-option input {
            width: 18px;
            height: 18px;
            cursor: pointer;
        }

        /* Signature Section */
        .signature-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px dashed var(--border-color);
        }

        .sig-box {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        /* Notice / Footer */
        .notice-box {
            margin-top: 30px;
            background-color: #fff9db;
            border-left: 4px solid #f59f00;
            padding: 15px;
            font-size: 0.9rem;
            border-radius: 4px;
        }

        .submit-btn {
            margin-top: 30px;
            width: 100%;
            background-color: #27ae60;
            color: white;
            border: none;
            padding: 14px;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 4px;
            cursor: pointer;
            transition: background 0.2s;
            text-transform: uppercase;
        }

        .submit-btn:hover {
            background-color: #219653;
        }

        /* Responsive Breakpoints */
        @media (max-width: 768px) {
            .top-meta-grid {
                grid-template-columns: 1fr;
            }
            .photo-box {
                width: 150px;
                margin: 0 auto;
            }
            .col-4, .col-3, .col-2, .col-6 {
                grid-column: span 12;
            }
            .grade-container {
                grid-template-columns: repeat(3, 1fr);
            }
            .signature-section {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

<div class="form-container">
    <form id="registrationForm" onsubmit="handleSubmit(event)">
        
        <!-- HEADER REGION -->
        <div class="header-section">
            <div class="header-main-title">Ethiopian Orthodox Tewahedo Church</div>
            
            <div class="top-meta-grid">
                <!-- Student Photo Box -->
                <div class="photo-box">
                    <span class="upload-label">Student Photo<br>(Click to upload)</span>
                    <input type="file" accept="image/*" onchange="previewImage(this, 'student-preview')">
                    <img id="student-preview" class="photo-preview" alt="Student Preview">
                </div>

                <!-- Center Meta Lines -->
                <div class="header-inputs">
                    <div class="header-row">
                        <label>Diocese:</label>
                        <input type="text" placeholder="Enter Diocese">
                    </div>
                    <div class="header-row">
                        <label>Woreda / Sub-City:</label>
                        <input type="text" placeholder="Enter Woreda/Sub-City">
                    </div>
                    <div class="header-row">
                        <label>Sunday School:</label>
                        <input type="text" placeholder="Enter Sunday School Name">
                    </div>
                </div>

                <!-- Parent Photo Box -->
                <div class="photo-box">
                    <span class="upload-label">Guardian Photo<br>(Click to upload)</span>
                    <input type="file" accept="image/*" onchange="previewImage(this, 'guardian-preview')">
                    <img id="guardian-preview" class="photo-preview" alt="Guardian Preview">
                </div>
            </div>

            <h2 style="margin: 10px 0; font-size: 1.6rem; color: var(--primary-color);">NEW STUDENT REGISTRATION FORM</h2>
        </div>

        <!-- SECTION 1: STUDENT INFO -->
        <div class="section-title">■ Student Information</div>
        <div class="form-grid">
            <div class="form-group col-4">
                <label>First Name</label>
                <input type="text" required>
            </div>
            <div class="form-group col-4">
                <label>Father's Name</label>
                <input type="text" required>
            </div>
            <div class="form-group col-4">
                <label>Grandfather's Name</label>
                <input type="text" required>
            </div>

            <div class="form-group col-4">
                <label>Date of Birth</label>
                <input type="date" id="dob" onchange="calculateAge()" required>
            </div>
            <div class="form-group col-2">
                <label>Gender</label>
                <select required>
                    <option value="">Select</option>
                    <option value="M">Male</option>
                    <option value="F">Female</option>
                </select>
            </div>
            <div class="form-group col-2">
                <label>Age</label>
                <input type="number" id="age" readonly style="background-color: #eee;">
            </div>
            <div class="form-group col-4">
                <label>Christian Name (Baptism Name)</label>
                <input type="text">
            </div>

            <div class="form-group col-6">
                <label>Spiritual Father's Name (Confessor Priest)</label>
                <input type="text">
            </div>
            <div class="form-group col-6">
                <label>Phone Number</label>
                <input type="tel">
            </div>

            <div class="form-group col-3">
                <label>Residential Sub-City</label>
                <input type="text">
            </div>
            <div class="form-group col-3">
                <label>Woreda</label>
                <input type="text">
            </div>
            <div class="form-group col-3">
                <label>House Number</label>
                <input type="text">
            </div>
            <div class="form-group col-3">
                <label>Academic Grade Level</label>
                <input type="text">
            </div>
        </div>

        <!-- SECTION 2: GUARDIAN INFO -->
        <div class="section-title">■ Parent / Guardian Information</div>
        <div class="form-grid">
            <div class="form-group col-12">
                <label>Full Name of Guardian</label>
                <input type="text" required>
            </div>
            
            <div class="form-group col-4">
                <label>Relationship to Student</label>
                <input type="text" required>
            </div>
            <div class="form-group col-4">
                <label>Woreda</label>
                <input type="text">
            </div>
            <div class="form-group col-4">
                <label>House Number</label>
                <input type="text">
            </div>
            <div class="form-group col-12">
                <label>Phone Number</label>
                <input type="tel" required>
            </div>
        </div>

        <!-- SECTION 3: ADDITIONAL DETAILS & CLASSES -->
        <div class="section-title">■ Additional Information</div>
        <div class="form-grid">
            <div class="form-group col-12">
                <label style="margin-bottom: 8px; font-weight: bold;">Select Registered Class / Level:</label>
                <div class="grade-container">
                    <label class="grade-option"><input type="radio" name="grade" value="1"> Grade 1</label>
                    <label class="grade-option"><input type="radio" name="grade" value="2"> Grade 2</label>
                    <label class="grade-option"><input type="radio" name="grade" value="3"> Grade 3</label>
                    <label class="grade-option"><input type="radio" name="grade" value="4"> Grade 4</label>
                    <label class="grade-option"><input type="radio" name="grade" value="5"> Grade 5</label>
                    <label class="grade-option"><input type="radio" name="grade" value="6"> Grade 6</label>
                    <label class="grade-option"><input type="radio" name="grade" value="7"> Grade 7</label>
                    <label class="grade-option"><input type="radio" name="grade" value="8"> Grade 8</label>
                    <label class="grade-option"><input type="radio" name="grade" value="9"> Grade 9</label>
                    <label class="grade-option"><input type="radio" name="grade" value="10"> Grade 10</label>
                    <label class="grade-option"><input type="radio" name="grade" value="11"> Grade 11</label>
                    <label class="grade-option"><input type="radio" name="grade" value="12"> Grade 12</label>
                </div>
            </div>
        </div>

        <!-- SIGNATURE REGIONS -->
        <div class="signature-section">
            <div class="sig-box">
                <div class="form-group">
                    <label>Registered By (Full Name)</label>
                    <input type="text">
                </div>
                <div class="form-group">
                    <label>Signature</label>
                    <input type="text" placeholder="Digital signature profile">
                </div>
                <div class="form-group">
                    <label>Date</label>
                    <input type="date">
                </div>
            </div>

            <div class="sig-box">
                <div class="form-group">
                    <label>Verified By Official (Full Name)</label>
                    <input type="text">
                </div>
                <div class="form-group">
                    <label>Signature / Stamp</label>
                    <input type="text" placeholder="Official validation path">
                </div>
                <div class="form-group">
                    <label>Date</label>
                    <input type="date">
                </div>
            </div>
        </div>

        <!-- FOOTER NOTICE BOX -->
        <div class="notice-box">
            <strong>Important Notice:</strong>
            <p style="margin: 5px 0 0 0;">Both the student's photo and the parent/guardian's photo must be attached together at the time of submission.</p>
        </div>

        <button type="submit" class="submit-btn">Submit Registration Form</button>
    </form>
</div>

<script>
    // Handles live display of selected uploads
    function previewImage(input, previewId) {
        const preview = document.getElementById(previewId);
        const label = input.previousElementSibling;
        
        if (input.files && input.files[0]) {
            const reader = new FileReader();
            reader.onload = function(e) {
                preview.src = e.target.result;
                preview.style.display = 'block';
                if(label) label.style.display = 'none';
            }
            reader.readAsDataURL(input.files[0]);
        }
    }

    // Dynamic age engine
    function calculateAge() {
        const dobInput = document.getElementById('dob').value;
        if (!dobInput) return;
        
        const dob = new Date(dobInput);
        const diffMs = Date.now() - dob.getTime();
        const ageDate = new Date(diffMs); 
        const calculatedAge = Math.abs(ageDate.getUTCFullYear() - 1970);
        
        document.getElementById('age').value = calculatedAge;
    }

    // Submission handler
    function handleSubmit(event) {
        event.preventDefault();
        alert('Registration Form Submitted Successfully!');
        console.log("Form processing complete.");
    }
</script>
<script type="module">
  // Import the functions you need from the SDKs you need
  import { initializeApp } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-app.js";
  import { getAnalytics } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-analytics.js";
  // TODO: Add SDKs for Firebase products that you want to use
  // https://firebase.google.com/docs/web/setup#available-libraries

  // Your web app's Firebase configuration
  // For Firebase JS SDK v7.20.0 and later, measurementId is optional
  const firebaseConfig = {
    apiKey: "AIzaSyCNFxZyWQxSiDCbmyzrUPg6xrY3jNocRoY",
    authDomain: "registration-form-40803.firebaseapp.com",
    projectId: "registration-form-40803",
    storageBucket: "registration-form-40803.firebasestorage.app",
    messagingSenderId: "890108667929",
    appId: "1:890108667929:web:c21edfe00c5ed99186a288",
    measurementId: "G-3KZ4LXDGY3"
  };

  // Initialize Firebase
  const app = initializeApp(firebaseConfig);
  const analytics = getAnalytics(app);
</script>

</body>
</html># felegegion
