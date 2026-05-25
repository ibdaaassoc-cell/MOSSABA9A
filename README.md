// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "AIzaSyAD_QY3uHbkq1Gwt_GhRSLJUB-RrBaQXKw",
  authDomain: "jeu44-9da18.firebaseapp.com",
  projectId: "jeu44-9da18",
  storageBucket: "jeu44-9da18.firebasestorage.app",
  messagingSenderId: "448532935468",
  appId: "1:448532935468:web:ad8338b306a5478e883289",
  measurementId: "G-3VEWT2GEZ2"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
