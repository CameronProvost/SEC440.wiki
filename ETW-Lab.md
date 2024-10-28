# **Event Tracing for Windows (ETW)**

**1. Deliverable #1: Finding Notepad and File Created using WPA**


**2. Deliverable #2: Finding Notepad and File Created using PrefView**

**3. Deliverable #3 - Submit a screenshot of the PowerShell provider output you found**

<img width="611" alt="Screenshot 2024-10-28 at 11 33 11 AM" src="https://github.com/user-attachments/assets/ecd8555f-c6ab-4f5c-b80c-8a4245698c86">

**4. Deliverable #4: provide a screenshot of your query mytrace1 output.**

<img width="608" alt="Screenshot 2024-10-28 at 11 34 16 AM" src="https://github.com/user-attachments/assets/3b8e33d9-f973-4150-bfb3-a2c0b93d4728">

**5. Deliverable #5: provide a screenshot of your query mytrace1 output showing the provider being added to this trace.**

<img width="608" alt="Screenshot 2024-10-28 at 11 35 18 AM" src="https://github.com/user-attachments/assets/2b4bb1b3-ef81-4cf6-96e0-7ef7f5195409">

**6. Deliverable #6: You are required to do the following (PLEASE READ CAREFULLY):**

<img width="598" alt="Screenshot 2024-10-28 at 11 42 50 AM" src="https://github.com/user-attachments/assets/241f420c-5c84-4da2-b495-e0d5c939dd68">


**7. Deliverable #7: provide a screenshot of your query showing that both mytrace1 and mytrace2 are running.**

<img width="613" alt="Screenshot 2024-10-28 at 11 43 47 AM" src="https://github.com/user-attachments/assets/b5b54a51-e5f7-4bf2-ae4c-b4e6db80ad49">


**8. Deliverable #8: provide a screenshot of your query showing that both mytrace1 and mytrace2 are no longer running and have been successfully stopped, similar to the output of 1.4.**

<img width="604" alt="Screenshot 2024-10-28 at 11 44 28 AM" src="https://github.com/user-attachments/assets/311151ff-42aa-430a-a4e8-fbb565ab4645">


**9. Deliverable #9: You are required to find traces of usage in the mytrace1.etl for all of the following:**

<img width="615" alt="Screenshot 2024-10-28 at 11 40 06 AM" src="https://github.com/user-attachments/assets/43109715-e308-4f34-b6e6-a77b15da3be2">
<img width="621" alt="Screenshot 2024-10-28 at 11 40 35 AM" src="https://github.com/user-attachments/assets/b7a2ea88-50a5-43b2-b777-9ed0d4ff3772">

**10. Deliverable #10: You are required to find PowerShell CmdLet traces of usage in the mytrace2.etl for all of the following:**

<img width="628" alt="Screenshot 2024-10-28 at 11 41 09 AM" src="https://github.com/user-attachments/assets/da10ffd3-cb51-49ed-89e2-0f800197b2ae">

**Deliverable #11: Use the methods and techniques that you have learned so far to analyze this file and find the following:**

What was the name of the process that loaded the suspicious DLL?

The process that loaded the suspicious DLL is Process (4656) (4656).

What was the name of the DLL?

The name of the DLL is rundll32.exe.

Where is this suspicious DLL loaded from (file location)?

The file location for the DLL is \Device/HarddiskVolume1\Windows\System32\rundll32.exe


**Reflection**

Through this lab I gained a better understanding of how Windows tracks and records events, and how to look for them using tools like  WPR and WPA. Looking through all the information can be difficult because of the number of events that occur, but learning how to filter through these events is very useful. I feel like I have gained a better understanding of these tools and how they can be used to look for malicious activity. 
