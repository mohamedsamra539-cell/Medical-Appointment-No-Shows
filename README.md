# 🏥 Medical Appointment No-Shows Analysis

This project analyzes a medical appointments dataset containing more than 110,000 appointment records. The main objective is to understand whether patients attend their scheduled appointments and identify the key factors associated with no-shows. 

---

## 📌 Executive Summary

**Project Objective:** Identify the primary factors driving patient no-shows and deliver data-driven recommendations to help the hospital improve appointment attendance rates.

### 🔑 Key Findings:
* **Overall Attendance Rate:** The analysis reveals that the overall attendance rate is **79.81%**, while the no-show rate stands at **20.19%** (approximately 1 out of every 5 patients misses their appointment).
* **Waiting Time:** This is the most critical factor. Patients who attended their appointments had an average wait time of only **2 days**, whereas the average wait time jumped to **11 days** for those who failed to show up.
* **SMS Reminders:** Counterintuitively, the no-show rate was higher among patients who received an SMS reminder compared to those who did not. This strongly suggests an issue with the timing, frequency, or messaging of the reminders.
* **Age Groups:** Young adults and mid-aged patients exhibit the highest no-show rates, while seniors (older adults) show the highest commitment to attending their appointments.
* **Geographic Location:** Certain neighborhoods show critical no-show rates. For instance, 'ILHAS OCEÂNICAS DE TRINDADE' recorded a 100% no-show rate, while other top areas range between 23% and 29% non-attendance.

### 💡 Actionable Recommendations:
* **Optimize Scheduling:** Minimize the lag time between the booking date and the actual appointment. Prioritize closer dates and implement intensive follow-ups for appointments with wait times exceeding 7 days.
* **Revamp SMS Strategy:** Review the SMS dispatch timeline. Reminders should be sent closer to the appointment (e.g., 24 to 48 hours prior) rather than too early, ensuring the patient doesn't forget.
* **Targeted Interventions:** Deploy focused campaigns and stricter verification protocols for younger age demographics and the high-risk neighborhoods identified in the analysis.

---

## 💻 Tech Stack & Tools Used
* **IDE:** VS Code (Jupyter Extension)
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib
