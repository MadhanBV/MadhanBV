<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/workspace-dark.svg">
  <img src="./assets/workspace-light.svg" width="100%" alt="Madhan BV — Full-stack software and applied AI. A leaf with circuit traces for veins.">
</picture>

[LinkedIn](https://www.linkedin.com/in/madhanbv/) · [GitHub](https://github.com/MadhanBV) · [Selected work](#selected-work) · [Toolkit](#engineering-toolkit)

I’m **Madhan BV**, a B.Tech Computer Science and Engineering student at Presidency University in Bengaluru. I build mobile and web apps for farmers, shopkeepers and students. I’m especially interested in how people can check an AI result or undo a mistake.

## Engineering snapshot

- **Building** · Kisan Netra, a mobile app for inspecting crops.
- **Exploring** · Local document retrieval with Ollama and ChromaDB.
- **Testing** · Cancelled payments, duplicate check-ins and expired QR codes.

## Selected work

### [Kisan Netra](https://github.com/MadhanBV/KISAN-NETRA-CHIP_TO_CROP-PROJECT) · What did the model see?

My Flutter prototype draws boxes on a leaf photo so a farmer can see which areas the model flagged. The [FastAPI endpoint](https://github.com/MadhanBV/KISAN-NETRA-CHIP_TO_CROP-PROJECT/blob/30c2c7ecee9c784f325f2d8da0df83993ce6b586/backend/app/routes/crop.py#L53) runs YOLO and requests guidance for the detected crop and condition. The report includes sources when available.

### [Shop Khata](https://github.com/MadhanBV/CREDIT-LEDGER-MONITIZATIONS-APP-FOR-GROCERY-SHOPSV1) · What if a payment is cancelled?

This Android ledger stores amounts in paise and keeps cancelled entries in the history. One [Kotlin test](https://github.com/MadhanBV/CREDIT-LEDGER-MONITIZATIONS-APP-FOR-GROCERY-SHOPSV1/blob/e2694f1a95c6a7f904ccd8d941ab1efee2920e93/app/src/test/java/com/example/LedgerMathTest.kt#L21) follows a ₹500 balance through ₹200 of new credit and a ₹300 payment. Cancelling that payment brings the balance back to ₹700.

### [OpenStream](https://github.com/MadhanBV/openstream--Web3-Algorand-Based-YouTube-Decentralization-Platform) · When does a play count as a view?

OpenStream pairs a React player with IPFS video storage. The [FastAPI service](https://github.com/MadhanBV/openstream--Web3-Algorand-Based-YouTube-Decentralization-Platform/blob/39c61f738115438c34292ac820cd2c9ee6e158f7/backend/app/services/view_tracking.py#L35) uses watch time to qualify views. The threshold is 20 seconds for a 40-second clip and 30 seconds for a two-minute video.

### [DocuLens AI](https://github.com/MadhanBV/AI_Powered_Document_Analyses_Platform) · Where was that text on the page?

I used Nemotron Parse to extract text and its position from document images. [Linked highlights](https://github.com/MadhanBV/AI_Powered_Document_Analyses_Platform/blob/25ef710044536539a3afd6fc9f726d31f2ade8a3/static/js/app.js#L416) in JavaScript let readers match each text block to the original page. A FastAPI route sends the extracted text to Gemini for follow-up questions.

### [GeoQR](https://github.com/MadhanBV/GeoQR_Secure_Location-Based_QR_Attendance_System) · Should this check-in count?

Students can forward a QR screenshot to someone outside the room. My [Flask check-in service](https://github.com/MadhanBV/GeoQR_Secure_Location-Based_QR_Attendance_System/blob/842dd71f1ae59fa765a8a38c666f7ebf12f3f0c7/services/attendance_service.py#L16) checks token expiry, duplicate submissions and distance from the venue before recording attendance in Firestore.

## Engineering toolkit

| Area | Tools I use |
| --- | --- |
| Languages | Python, JavaScript, TypeScript, Dart, Kotlin |
| Web and mobile | React, Vite, Tailwind CSS, Flutter, Jetpack Compose |
| Backend and data | FastAPI, Flask, Node.js, PostgreSQL, Firestore |
| Applied AI | YOLO, OpenCV, Ollama, ChromaDB |
| Tooling | Docker, Git, GitHub |

## Experience and community

- **Agrowvitz Innovations Pvt. Ltd.** · Internship work on agritech software and applied AI.
- **Presidency University** · Technical Lead at GDG On Campus and student coordinator in the Disaster Risk Reduction Club.

[Connect on LinkedIn](https://www.linkedin.com/in/madhanbv/) · [Browse my repositories](https://github.com/MadhanBV?tab=repositories)

*Found an edge case? Send me the smallest example that reproduces it.*
