**import** React, { useState, useEffect } from 'react';
import { initializeApp } from 'firebase/app';
import {
  getAuth,
  signInAnonymously,
  signInWithCustomToken,
  onAuthStateChanged,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut
} from 'firebase/auth';
import {
  getFirestore,
  doc,
  setDoc,
  getDoc,
  collection,
  query,
  onSnapshot
} from 'firebase/firestore';

// Firebase configuration - MANDATORY: Use global variables provided by Canvas
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const auth = getAuth(app);

// Main App component
const App = () => {
  // State for language: 'ar' for Arabic, 'en' for English
  const [language, setLanguage] = useState('ar'); // Default to Arabic as per user request

  // Translations object
  const translations = {
    en: {
      appName: "My Better Life App",
      appSlogan: "Empowering your well-being, one step at a time.",
      messageAlertSent: "Simulated Emergency Alert Sent! Your contacts have been notified.",
      nearestHospital: "Nearest Hospital Found:",
      simulatedLocation: "(Simulated location. In a real app, this would be your actual nearest hospital.)",
      emergencyAssistance: "Emergency Assistance",
      emergencyDesc: "In case of emergency, quickly alert your designated contacts and the nearest medical facility.",
      sendEmergencyAlert: "Send Emergency Alert",
      yourEmergencyContacts: "Your Emergency Contacts:",
      healthTracker: "Health Tracker",
      waterIntake: "Water Intake",
      glasses: "glasses",
      addGlass: "Add Glass",
      howAreYouFeeling: "How are you feeling today?",
      selectMood: "Select Mood",
      moodHappy: "😊 Happy",
      moodNeutral: "😐 Neutral",
      moodSad: "😔 Sad",
      moodEnergetic: "⚡ Energetic",
      moodTired: "😴 Tired",
      youAreFeeling: "You are feeling:",
      personalizedTip: "Personalized Well-being Tip",
      getPersonalizedTip: "Get Personalized Tip ✨",
      clickForTip: "Click below to get a personalized tip!",
      failedToGenerateTip: "Failed to generate personalized tip. Please try again.",
      errorGeneratingTip: "Error generating personalized tip. Check your connection.",
      fallbackTip1: "Take a moment to breathe deeply and relax.",
      fallbackTip2: "Remember to take short breaks throughout your day.",
      dailyReflection: "Daily Reflection",
      getReflectionPrompt: "Get Reflection Prompt ✨",
      clickForReflection: "Click below for a thought-provoking question!",
      failedToGenerateReflection: "Failed to generate reflection prompt. Please try again.",
      errorGeneratingReflection: "Error generating reflection prompt. Check your connection.",
      fallbackReflection1: "What is one thing you are grateful for today?",
      fallbackReflection2: "What is one small step you can take towards your goals today?",
      dailyPositivity: "Daily Dose of Positivity",
      generateNewAffirmation: "Generate New Affirmation ✨",
      failedToGenerateAffirmation: "Failed to generate affirmation. Please try again.",
      errorGeneratingAffirmation: "Error generating affirmation. Check your connection.",
      medicalRecords: "Medical Records & Insurance Claims",
      medicalRecordsNote: "**Note:** Real-world integration with medical insurance claims and patient medical history requires secure backend systems, compliance with healthcare privacy regulations (e.g., HIPAA, GDPR), and direct API agreements with hospitals, insurance providers, and Electronic Health Record (EHR) systems. This section is conceptual for demonstration purposes.",
      accessMedicalHistory: "Access Medical History (Conceptual)",
      submitInsuranceClaim: "Submit Insurance Claim (Conceptual)",
      advertisingMonetization: "Advertising & Monetization",
      advertisingNote: "**Note:** This section is conceptual. In a real application, advertising could be integrated here to generate revenue. This would involve integrating with advertising networks (e.g., Google AdSense, AdMob) and adhering to their policies.",
      simulateAdDisplay: "Simulate Ad Display",
      simulatingAd: "Simulating an ad display. In a real app, an advertisement would appear here!",
      medicationReminders: "Medication Reminders",
      addMedication: "Add Medication",
      medicationName: "Medication Name",
      dosage: "Dosage",
      time: "Time (HH:MM)",
      addReminder: "Add Reminder",
      noMedications: "No medications added yet.",
      pharmacyIntegration: "Pharmacy Integration",
      pharmacyIntegrationNote: "**Note:** This feature is conceptual. Real-world pharmacy integration requires secure data sharing, compliance with healthcare regulations, and direct agreements with pharmacies. It would allow pharmacists to monitor patient medication needs and fulfill requests.",
      pharmacyDashboard: "Pharmacy Dashboard (Conceptual)",
      requestRefill: "Request Refill (Conceptual)",
      copyright: "© 2024 @M.elmourabaa and Gemini. Powered by Gemini 2.5. All rights reserved.",
      contactName1: "Family Member 1",
      contactName2: "Friend/Neighbor",
      loginTitle: "Welcome to My Better Life App",
      loginEmail: "Email",
      loginPassword: "Password",
      loginButton: "Login",
      registerButton: "Register",
      loginOrRegister: "Don't have an account? Register here.",
      registerOrLogin: "Already have an account? Login here.",
      loginSuccess: "Logged in successfully!",
      registerSuccess: "Registered successfully! Please log in.",
      loginError: "Login failed. Please check your credentials.",
      registerError: "Registration failed. Email might be in use or password too weak.",
      logoutButton: "Logout",
      biometricLogin: "Biometric / Identity Login (Conceptual)",
      userIdDisplay: "User ID:",
      biometricNote: "**Note:** Biometric/Identity login requires advanced device integration and strict security protocols. This is a conceptual placeholder.",
      pleaseLogin: "Please login or register to access the app.",
      medicationReminderNote: "(These medication reminders are simulated. In a real app, they could send notifications or alerts via Wi-Fi or to contacts.)",
    },
    ar: {
      appName: "تطبيق حياتي أفضل",
      appSlogan: "تمكين رفاهيتك، خطوة بخطوة.",
      messageAlertSent: "تم إرسال تنبيه طوارئ محاكاة! تم إخطار جهات اتصالك.",
      nearestHospital: "تم العثور على أقرب مستشفى:",
      simulatedLocation: "(موقع محاكى. في تطبيق حقيقي، سيكون هذا أقرب مستشفى فعلي لك.)",
      emergencyAssistance: "مساعدة الطوارئ",
      emergencyDesc: "في حالات الطوارئ، قم بتنبيه جهات اتصالك وأقرب مرفق طبي بسرعة.",
      sendEmergencyAlert: "إرسال تنبيه طوارئ",
      yourEmergencyContacts: "جهات اتصالك للطوارئ:",
      healthTracker: "متتبع الصحة",
      waterIntake: "كمية شرب الماء",
      glasses: "أكواب",
      addGlass: "أضف كوب",
      howAreYouFeeling: "كيف تشعر اليوم؟",
      selectMood: "اختر الحالة المزاجية",
      moodHappy: "😊 سعيد",
      moodNeutral: "😐 محايد",
      moodSad: "😔 حزين",
      moodEnergetic: "⚡ نشيط",
      moodTired: "😴 متعب",
      youAreFeeling: "أنت تشعر:",
      personalizedTip: "نصيحة شخصية للرفاهية",
      getPersonalizedTip: "احصل على نصيحة شخصية ✨",
      clickForTip: "انقر أدناه للحصول على نصيحة مخصصة!",
      failedToGenerateTip: "فشل في إنشاء النصيحة المخصصة. الرجاء المحاولة مرة أخرى.",
      errorGeneratingTip: "خطأ في إنشاء النصيحة المخصصة. تحقق من اتصالك.",
      fallbackTip1: "خذ لحظة للتنفس بعمق والاسترخاء.",
      fallbackTip2: "تذكر أن تأخذ فترات راحة قصيرة على مدار يومك.",
      dailyReflection: "تأمل يومي",
      getReflectionPrompt: "احصل على سؤال للتأمل ✨",
      clickForReflection: "انقر أدناه للحصول على سؤال مثير للتفكير!",
      failedToGenerateReflection: "فشل في إنشاء سؤال التأمل. الرجاء المحاولة مرة أخرى.",
      errorGeneratingReflection: "خطأ في إنشاء سؤال التأمل. تحقق من اتصالك.",
      fallbackReflection1: "ما هو الشيء الوحيد الذي تشعر بالامتنان له اليوم؟",
      fallbackReflection2: "ما هي خطوة صغيرة يمكنك اتخاذها نحو أهدافك اليوم؟",
      dailyPositivity: "جرعة يومية من الإيجابية",
      generateNewAffirmation: "توليد تأكيد جديد ✨",
      failedToGenerateAffirmation: "فشل في إنشاء التأكيد. الرجاء المحاولة مرة أخرى.",
      errorGeneratingAffirmation: "خطأ في إنشاء التأكيد. تحقق من اتصالك.",
      medicalRecords: "السجلات الطبية ومطالبات التأمين",
      medicalRecordsNote: "**ملاحظة:** يتطلب التكامل الفعلي مع مطالبات التأمين الطبي والسجل الطبي للمريض أنظمة خلفية آمنة، والامتثال للوائح خصوصية الرعاية الصحية (مثل HIPAA، GDPR)، واتفاقيات API مباشرة مع المستشفيات ومقدمي التأمين وأنظمة السجلات الصحية الإلكترونية (EHR). هذا القسم مفاهيمي لأغراض العرض التوضيحي.",
      accessMedicalHistory: "الوصول إلى السجل الطبي (مفاهيمي)",
      submitInsuranceClaim: "تقديم مطالبة تأمين (مفاهيمي)",
      advertisingMonetization: "الإعلانات وتحقيق الدخل",
      advertisingNote: "**ملاحظة:** هذا القسم مفاهيمي. في تطبيق حقيقي، يمكن دمج الإعلانات هنا لتوليد الإيرادات. سيتضمن ذلك التكامل مع شبكات الإعلانات (مثل Google AdSense، AdMob) والالتزام بسياساتها.",
      simulateAdDisplay: "محاكاة عرض إعلان",
      simulatingAd: "محاكاة عرض إعلان. في تطبيق حقيقي، سيظهر إعلان هنا!",
      medicationReminders: "تذكيرات الأدوية",
      addMedication: "إضافة دواء",
      medicationName: "اسم الدواء",
      dosage: "الجرعة",
      time: "الوقت (ساعة:دقيقة)",
      addReminder: "إضافة تذكير",
      noMedications: "لم يتم إضافة أدوية بعد.",
      pharmacyIntegration: "تكامل الصيدليات",
      pharmacyIntegrationNote: "**ملاحظة:** هذه الميزة مفاهيمية. يتطلب التكامل الفعلي للصيدليات مشاركة آمنة للبيانات، والامتثال للوائح الرعاية الصحية، واتفاقيات مباشرة مع الصيدليات. سيتيح ذلك للصيادلة مراقبة احتياجات الأدوية للمرضى وتلبية الطلبات.",
      pharmacyDashboard: "لوحة تحكم الصيدلية (مفاهيمي)",
      requestRefill: "طلب إعادة تعبئة (مفاهيمي)",
      copyright: "© 2024 @M.elmourabaa و Gemini. مدعوم بواسطة Gemini 2.5. جميع الحقوق محفوظة.",
      contactName1: "فرد من العائلة 1",
      contactName2: "صديق/جار",
      loginTitle: "مرحباً بك في تطبيق حياتي أفضل",
      loginEmail: "البريد الإلكتروني",
      loginPassword: "كلمة المرور",
      loginButton: "تسجيل الدخول",
      registerButton: "تسجيل حساب",
      loginOrRegister: "ليس لديك حساب؟ سجل هنا.",
      registerOrLogin: "هل لديك حساب بالفعل؟ سجل الدخول هنا.",
      loginSuccess: "تم تسجيل الدخول بنجاح!",
      registerSuccess: "تم التسجيل بنجاح! الرجاء تسجيل الدخول.",
      loginError: "فشل تسجيل الدخول. الرجاء التحقق من بيانات الاعتماد.",
      registerError: "فشل التسجيل. قد يكون البريد الإلكتروني مستخدمًا أو كلمة المرور ضعيفة جدًا.",
      logoutButton: "تسجيل الخروج",
      biometricLogin: "تسجيل الدخول بالقياسات الحيوية / الهوية (مفاهيمي)",
      userIdDisplay: "معرف المستخدم:",
      biometricNote: "**ملاحظة:** يتطلب تسجيل الدخول بالقياسات الحيوية/الهوية تكاملاً متقدمًا مع الجهاز وبروتوكولات أمان صارمة. هذا مجرد مكان مفهومي.",
      pleaseLogin: "الرجاء تسجيل الدخول أو التسجيل للوصول إلى التطبيق.",
      medicationReminderNote: "(تذكيرات الأدوية هذه محاكاة. في تطبيق حقيقي، يمكنها إرسال إشعارات أو تنبيهات عبر Wi-Fi أو إلى جهات الاتصال.)",
    }
  };

  // Function to get translated text
  const t = (key) => translations[language][key] || key;

  // State for authentication
  const [user, setUser] = useState(null);
  const [loadingAuth, setLoadingAuth] = useState(true);
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [isRegistering, setIsRegistering] = useState(false); // To toggle between login/register forms

  // State for emergency contacts
  const [emergencyContacts, setEmergencyContacts] = useState([
    { name: t('contactName1'), phone: '123-456-7890' },
    { name: t('contactName2'), phone: '098-765-4321' },
  ]);

  // Update emergency contacts when language changes
  useEffect(() => {
    setEmergencyContacts([
      { name: t('contactName1'), phone: '123-456-7890' },
      { name: t('contactName2'), phone: '098-765-4321' },
    ]);
  }, [language]);


  // State for health tracking (simple examples)
  const [waterIntake, setWaterIntake] = useState(0);
  const [mood, setMood] = useState('');
  const [affirmation, setAffirmation] = useState('');
  const [isGeneratingAffirmation, setIsGeneratingAffirmation] = useState(false);
  const [personalizedTip, setPersonalizedTip] = useState('');
  const [isGeneratingTip, setIsGeneratingTip] = useState(false);
  const [reflectionPrompt, setReflectionPrompt] = useState('');
  const [isGeneratingReflection, setIsGeneratingReflection] = useState(false);
  const [message, setMessage] = useState(''); // For custom messages instead of alert()
  const [nearestHospital, setNearestHospital] = useState(null);
  const [userLocation, setUserLocation] = useState({ lat: 0, lon: 0 }); // Simulated user location

  // State for medication reminders
  const [medications, setMedications] = useState([]);
  const [newMedication, setNewMedication] = useState({ name: '', dosage: '', time: '' });


  // List of positive affirmations (as fallbacks or initial values)
  const defaultAffirmations = [
    "You are capable of amazing things.",
    "Every day is a new opportunity to grow.",
    "Your strength is greater than any struggle.",
    "Believe in yourself and all that you are.",
    "You are worthy of happiness and success.",
    "Today is a gift, that's why it's called the present.",
    "Small steps every day lead to big results.",
    "Your potential is limitless.",
    "Embrace the journey, not just the destination."
  ];

  // Simulated Hospitals (for demonstration purposes)
  const hospitals = [
    { name: t('مستشفى المدينة العام'), lat: 34.0522, lon: -118.2437, address: t('شارع رئيسي 123') },
    { name: t('مركز الرعاية المجتمعية'), lat: 34.0600, lon: -118.2500, address: t('شارع البلوط 456') },
    { name: t('مستشفى سانت جود الطبي'), lat: 34.0450, lon: -118.2300, address: t('زقاق الصنوبر 789') },
  ];

  // Function to calculate distance (simplified Haversine for demo)
  const calculateDistance = (lat1, lon1, lat2, lon2) => {
    const R = 6371; // Radius of Earth in kilometers
    const dLat = (lat2 - lat1) * Math.PI / 180;
    const dLon = (lon2 - lon1) * Math.PI / 180;
    const a =
      Math.sin(dLat / 2) * Math.sin(dLat / 2) +
      Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
      Math.sin(dLon / 2) * Math.sin(dLon / 2);
    const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    const distance = R * c; // Distance in km
    return distance;
  };

  // Effect to get user location and find nearest hospital on component mount
  useEffect(() => {
    // Simulate getting user's location (in a real app, use navigator.geolocation)
    const simulateUserLocation = () => {
      // For demo, setting a fixed location near the hospitals
      const demoLat = 34.0550;
      const demoLon = -118.2450;
      setUserLocation({ lat: demoLat, lon: demoLon });

      let closestHospital = null;
      let minDistance = Infinity;

      hospitals.forEach(hospital => {
        const dist = calculateDistance(demoLat, demoLon, hospital.lat, hospital.lon);
        if (dist < minDistance) {
          minDistance = dist;
          closestHospital = hospital;
        }
      });
      setNearestHospital(closestHospital);
    };

    simulateUserLocation();
    const randomIndex = Math.floor(Math.random() * defaultAffirmations.length);
    setAffirmation(defaultAffirmations[randomIndex]);
  }, [language]); // Re-run when language changes to update hospital names

  // Firebase Auth Listener and initial sign-in
  useEffect(() => {
    const unsubscribe = onAuthStateChanged(auth, async (currentUser) => {
      if (currentUser) {
        setUser(currentUser);
        // Fetch user-specific data (e.g., medications)
        const userMedicationsRef = collection(db, `artifacts/${appId}/users/${currentUser.uid}/medications`);
        onSnapshot(userMedicationsRef, (snapshot) => {
          const meds = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
          setMedications(meds);
        });
      } else {
        setUser(null);
        setMedications([]); // Clear medications if logged out
      }
      setLoadingAuth(false);
    });

    // Initial sign-in with custom token or anonymously
    const initialSignIn = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (error) {
        console.error("Firebase initial sign-in error:", error);
      }
    };
    initialSignIn();

    return () => unsubscribe(); // Cleanup listener on unmount
  }, []);

  // Function to handle user registration
  const handleRegister = async () => {
    try {
      setMessage('');
      await createUserWithEmailAndPassword(auth, email, password);
      setMessage(t('registerSuccess'));
      setIsRegistering(false); // Switch to login form after registration
      setEmail('');
      setPassword('');
    } catch (error) {
      console.error("Registration error:", error);
      setMessage(t('registerError') + ` (${error.message})`);
    }
  };

  // Function to handle user login
  const handleLogin = async () => {
    try {
      setMessage('');
      await signInWithEmailAndPassword(auth, email, password);
      setMessage(t('loginSuccess'));
      setEmail('');
      setPassword('');
    } catch (error) {
      console.error("Login error:", error);
      setMessage(t('loginError') + ` (${error.message})`);
    }
  };

  // Function to handle user logout
  const handleLogout = async () => {
    try {
      setMessage('');
      await signOut(auth);
      setMessage(language === 'ar' ? 'تم تسجيل الخروج بنجاح.' : 'Logged out successfully.');
    } catch (error) {
      console.error("Logout error:", error);
      setMessage(language === 'ar' ? 'فشل تسجيل الخروج.' : 'Logout failed.');
    }
  };

  // Function to simulate sending an emergency alert
  const sendEmergencyAlert = () => {
    let alertMessage = t('messageAlertSent');
    if (nearestHospital) {
      alertMessage += ` ${t('nearestHospital')}: ${nearestHospital.name} (${nearestHospital.address}).`;
    }
    setMessage(alertMessage);
    console.log('Emergency Alert Triggered!');
    emergencyContacts.forEach(contact => {
      console.log(`Notifying ${contact.name} at ${contact.phone}`);
    });
    if (nearestHospital) {
      console.log(`Also alerting nearest hospital: ${nearestHospital.name}`);
    }
  };

  // Function to increase water intake
  const increaseWaterIntake = () => {
    setWaterIntake(prev => prev + 1);
  };

  // Function to set mood
  const handleMoodChange = (event) => {
    setMood(event.target.value);
  };

  // Function to generate a new affirmation using Gemini API
  const generateNewAffirmation = async () => {
    setIsGeneratingAffirmation(true);
    setMessage(''); // Clear previous messages

    try {
      let chatHistory = [];
      chatHistory.push({ role: "user", parts: [{ text: `Generate a short, positive, and uplifting affirmation in ${language === 'ar' ? 'Arabic' : 'English'}. Keep it concise, around 10-15 words.` }] });
      const payload = { contents: chatHistory };
      const apiKey = ""; // If you want to use models other than gemini-2.0-flash or imagen-3.0-generate-002, provide an API key here. Otherwise, leave this as-is.
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${apiKey}`;

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      const result =

**Full Changelog**: https://github.com/ELMOURABEA/MY-BETTER-LIFE_M.ELMOURABEA-/commits/M.A.M.v.1