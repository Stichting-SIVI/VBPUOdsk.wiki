### **Activity Diagram** ##

This activity diagram outlines various scenarios for handling error situations between the **Pension Service Provider (PSP)** and the **Fiduciary Manager (FM)**. The scenarios involve synchronous and asynchronous validations with varying outcomes, such as approved, rejected, or invalid feedback messages. The flow demonstrates the sequence of interactions, validations, and responses between the participants.

![](https://private-user-images.githubusercontent.com/1950322/406132316-db97b1ac-f3e8-4773-bef9-91c74801c1ed.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgwMDAxMDMsIm5iZiI6MTczNzk5OTgwMywicGF0aCI6Ii8xOTUwMzIyLzQwNjEzMjMxNi1kYjk3YjFhYy1mM2U4LTQ3NzMtYmVmOS05MWM3NDgwMWMxZWQucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDEyNyUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTAxMjdUMTc0MzIzWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MDU5Zjc3OWRlMWEwZWExOGMzN2E5NWVmZDg0NDY5ZDg2ODQ4MWYyYmFiNGNmMTBlOGIxNjVhZmEyNzFkY2MzOCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.WjUFP3_S3ZXHj37p5KmL7u4MilIvAF-9djPDpZjLw1Q)

Source: [issue #75](https://github.com/dma61/VBPUOdsk/issues/75#issuecomment-2520678687)

----
### **Activity Diagram** as text:

#### **Scenario 1: Synchronous Validation - OK**
- **PSP** sends `Bericht_1._Vermogen_(0001a)` to **FM**.
- **FM** performs validations.
- If the validations are successful, **FM** returns an HTTP status `200` (approved) without a response body.

---

#### **Scenario 2: Synchronous Validation - NOK**
- **PSP** sends `Bericht_1._Vermogen_(0001a)` to **FM**.
- **FM** performs validations.
- If the validations fail, **FM** returns an HTTP status `400` (bad request) and includes a `VBPUO_Feedback_Message` as the response body, detailing the issues.

---

#### **Scenario 3: Asynchronous Validation - OK**
- **PSP** sends `Bericht_1._Vermogen_(0001a)` to **FM**.
- **FM** performs technical validation and responds with an HTTP status `202` (accepted).
- **FM** then performs functional and back-office validations.
- Upon successful validation, **FM** sends a `VBPUO_Feedback_Message` with the status "Geaccepteerd" (field `STATUSTYPE`) to **PSP**.
- **PSP** processes the message and confirms with an HTTP status `200` or `201` (created/processed).

---

#### **Scenario 4: Asynchronous Validation - NOK**
- **PSP** sends `Bericht_1._Vermogen_(0001a)` to **FM**.
- **FM** performs technical validation and responds with an HTTP status `202` (accepted).
- **FM** then performs functional and back-office validations.
- If the validations fail, **FM** sends a `VBPUO_Feedback_Message` with the status "Afgewezen" (field `STATUSTYPE`) to **PSP**.
- **PSP** processes the rejection and responds with an HTTP status `200` or `422` (unprocessable).

---

#### **Scenario 5: Asynchronous Validation - NOK with an Invalid Feedback Message**
- **PSP** sends `Bericht_1._Vermogen_(0001a)` to **FM**.
- **FM** performs technical validation and responds with an HTTP status `202` (accepted).
- **FM** performs functional and back-office validations.
- **FM** sends a `VBPUO_Feedback_Message` with the status "Afgewezen" (field `STATUSTYPE`), but the message is invalid.
- **PSP** processes the message and responds with an HTTP status `400` (bad request).
- **FM** may escalate by contacting **PSP** through an alternative channel.

---

#### **Scenario 6: Asynchronous Validation - OK with an Invalid Feedback Message**
- **PSP** sends `Bericht_1._Vermogen_(0001a)` to **FM**.
- **FM** performs technical validation and responds with an HTTP status `202` (accepted).
- **FM** performs functional and back-office validations.
- **FM** sends a `VBPUO_Feedback_Message` with the status "Geaccepteerd" (field `STATUSTYPE`), but the message is invalid.
- **PSP** processes the message and responds with an HTTP status `400` (bad request).
- **FM** may escalate by contacting **PSP** through an alternative channel.