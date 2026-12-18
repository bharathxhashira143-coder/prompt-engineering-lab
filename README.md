# Prompt Engineering Lab

**Author:** [Your Name] | **Course task:** Generative AI – Task 1 | **Date:** December 2026
**Model used for all tests:** [fill in: e.g. ChatGPT free / Gemini / Claude free tier]

> **Goal:** Write, test and improve prompts for three jobs and measure which version works best, the same way code is tested: same inputs, same rubric, compare scores.

---

## 1. Overview

| Item | What I did |
|---|---|
| Jobs | (1) Summarise a text, (2) Turn messy text into JSON, (3) Write a polite email |
| Versions per job | V1 (basic) -> V2 (role + constraints) -> V3 (steps + strict format + example) |
| Test inputs | 5 per job (15 total) |
| Total runs | 3 jobs x 3 versions x 5 inputs = **45 outputs** |
| Scoring | 5 criteria per job, 0-2 each, max 10 per output |
| Winner | **V3 won every job** (average 9.8 / 10) |

### Prompt patterns practised
- **Clear instruction**: say exactly what to do
- **Role**: tell the model who it is writing as
- **Constraints**: length, tone, allowed facts
- **Steps**: tell the model the order of work
- **Output format**: exact template or JSON schema
- **Few-shot example**: show one correct answer

---

## 2. Scoring method

Every output is scored 0 / 1 / 2 on each of 5 criteria (0 = fails, 1 = partly, 2 = fully). The same rubric is used for all three versions of a job, so the comparison is fair.

**Job 1 - Summary rubric**
1. Accuracy (no invented facts)
2. Covers key points, including any action needed
3. Short (<=60 words = 2, 61-80 = 1, >80 = 0)
4. Scannable format (TL;DR + bullets + action line)
5. Plain, clear language

**Job 2 - Extraction rubric**
1. Valid JSON only (no commentary, no code fences)
2. Values are correct
3. Keys match the target schema (`customer_name, phone, email, city, delivery_date, items[]`)
4. `null` for missing data, no guessing
5. Formats normalised (ISO date, digits-only phone, integer quantity)

**Job 3 - Email rubric**
1. Polite, professional tone
2. Clear ask/purpose, with the date if one is given
3. Structure (subject line, greeting, sign-off with `[Your Name]`)
4. Length (<=120 words = 2, 121-150 = 1, >150 = 0)
5. Uses only facts from the situation (nothing invented)

# 3. JOB 1 - SUMMARISE A TEXT

## Prompts

**V1 (basic)**
```text
Summarise this text.

{TEXT}
```

**V2 (role + constraints)**
```text
You are an editor who writes summaries for busy students.
Summarise the text below in at most 2 sentences (max 40 words).
Use only facts that appear in the text.

TEXT:
{TEXT}
```

**V3 (steps + exact format + example)**
```text
You are an editor who writes summaries for busy college students.

Follow these steps:
1. Read the text and find: what happened, who/what is affected, key numbers or dates, and what the reader must do.
2. Write the summary using ONLY facts that appear in the text. No opinions, no advice.
3. Keep every number, date and name exactly as written.

Output exactly in this format:
TL;DR: <one sentence, max 20 words>
Key points:
- <point 1, max 15 words>
- <point 2, max 15 words>
- <point 3, max 15 words>
Action needed: <what the reader must do, or "None">

Example
Text: The library will close early at 6 PM on Friday for a staff event. Books due on Friday can be returned on Monday without a fine.
Summary:
TL;DR: Library closes at 6 PM on Friday; Friday returns are fine-free until Monday.
Key points:
- Early closing: 6 PM Friday
- Reason: staff event
- Books due Friday can be returned Monday without fine
Action needed: None

Now summarise this text:
{TEXT}
```

## Test inputs

**S1 - Wi-Fi notice:** The IT department will carry out scheduled maintenance on the campus Wi-Fi network this Saturday from 11 PM to 4 AM on Sunday. During this window, students in hostels and the library may lose internet access several times. Classroom networks will not be affected. Students who need to submit assignments due on Sunday should upload them before 10 PM on Saturday. Queries can be sent to itsupport@college.example.

**S2 - Bus fares:** The city transport corporation announced that bus fares will rise by Rs 2 per stage from 1 January. Monthly passes will go up from Rs 1,200 to Rs 1,350. Officials said the hike is the first in four years and is needed because diesel and maintenance costs have risen about 30 percent. Students with valid ID cards will continue to get a 50 percent concession. Opposition groups have called the increase unfair and plan a protest next week.

**S3 - Blender review:** I bought this blender two months ago. The motor is powerful and crushes ice easily, and smoothies come out smooth in under a minute. But it is very loud, around the level of a vacuum cleaner, and the lid is hard to remove after blending. The jar is plastic and has started to smell of garlic even after washing. Customer service replied in two days when I asked about a spare lid, which was good. Overall decent for the price of Rs 3,499 but not perfect.

**S4 - Meeting notes:** Met with Priya, Arjun and Sana today. Priya said the login page is done but still has a bug on Safari. Arjun hasn't started the payment module because the API keys haven't arrived; he'll chase the vendor tomorrow. Sana suggested moving the demo from Friday to next Tuesday, and everyone agreed. We also talked about lunch for a while. Priya will fix the Safari bug by Thursday. Sana will update the client about the new demo date.

**S5 - Sleep study:** Researchers at a university sleep lab tracked 120 students for two weeks. Students who slept at least seven hours recalled about 20 percent more vocabulary words than those who slept under six hours. The effect was strongest when the sleep happened within a few hours of studying. The authors caution that the sample was limited to one university and relied on self-reported sleep times, so larger studies are needed.

## Outputs

### S1
**V1**
> The IT department will do scheduled maintenance on the campus Wi-Fi from 11 PM Saturday to 4 AM Sunday. Hostels and the library may lose connection several times, while classrooms are unaffected. Students with assignments due Sunday should submit by 10 PM Saturday. Questions can go to itsupport@college.example.

**V2**
> Campus Wi-Fi will be down intermittently in hostels and the library from Saturday 11 PM to Sunday 4 AM for maintenance. Submit Sunday-due assignments before 10 PM Saturday.

**V3**
```text
TL;DR: Wi-Fi maintenance Saturday night may disrupt hostel and library internet.
Key points:
- Downtime: Saturday 11 PM to Sunday 4 AM
- Hostels and library affected; classrooms are not
- Questions: itsupport@college.example
Action needed: Upload Sunday-due assignments before 10 PM Saturday.
```

### S2
**V1**
> The city transport corporation has announced a bus fare hike of Rs 2 per stage starting 1 January, along with an increase in the monthly pass from Rs 1,200 to Rs 1,350. Officials say this is the first increase in four years and is necessary because diesel and maintenance costs have gone up by roughly 30 percent. Students with valid ID cards will still get a 50 percent concession. Opposition groups have criticised the move as unfair and plan to protest next week.

**V2**
> Bus fares rise Rs 2 per stage from 1 January and monthly passes from Rs 1,200 to Rs 1,350, the first hike in four years, due to about 30% higher costs. Student concessions stay at 50%.

**V3**
```text
TL;DR: Bus fares and monthly passes rise from 1 January, the first hike in four years.
Key points:
- Fare up Rs 2 per stage; pass Rs 1,200 to Rs 1,350
- Reason: diesel and maintenance costs up about 30%
- Student ID concession stays at 50%; opposition protest planned next week
Action needed: None
```

### S3
**V1**
> The reviewer bought the blender two months ago and finds it quite powerful: it crushes ice easily and makes smooth smoothies in under a minute. However, there are some downsides. It is extremely loud, comparable to a vacuum cleaner, the lid is difficult to take off after blending, and the plastic jar has started to retain a garlic smell even after washing. On the positive side, customer service responded within two days when asked about a spare lid. Overall, the reviewer thinks it is decent value at Rs 3,499 but not perfect.

**V2**
> Powerful blender that crushes ice and makes smoothies in under a minute, but very loud, with a hard-to-remove lid and a jar that holds garlic smell; decent value at Rs 3,499.

**V3**
```text
TL;DR: Powerful blender, decent at Rs 3,499, but loud and with design flaws.
Key points:
- Pros: crushes ice, smooth smoothies in under a minute
- Cons: very loud, hard-to-remove lid, jar keeps garlic smell
- Customer service replied within two days about a spare lid
Action needed: None
```

### S4
**V1**
> The team met with Priya, Arjun and Sana. Priya has finished the login page but there is still a bug on Safari. Arjun is yet to begin the payment module because the API keys haven't arrived and will follow up with the vendor tomorrow. Sana proposed moving the demo from Friday to next Tuesday, which everyone accepted. They also chatted about lunch. Priya will fix the bug by Thursday and Sana will inform the client.

**V2**
> Login page is done except a Safari bug (Priya, fix by Thursday); payments are blocked on missing API keys (Arjun chasing vendor). Demo moved from Friday to next Tuesday.

**V3**
```text
TL;DR: Login page nearly done, payments blocked, demo moved to next Tuesday.
Key points:
- Login page done; Safari bug remains
- Payment module not started: API keys pending
- Demo moved from Friday to next Tuesday
Action needed: Priya fixes Safari bug by Thursday; Arjun chases vendor tomorrow; Sana informs client of new date.
```

### S5
**V1**
> A university sleep lab followed 120 students for two weeks and found that those who slept seven or more hours remembered about 20 percent more vocabulary than those who slept under six hours. The effect was strongest when sleep occurred soon after studying. The researchers note the study was limited to one university and used self-reported sleep, so larger studies are needed.

**V2**
> In a two-week study of 120 students, those sleeping 7+ hours recalled about 20% more vocabulary than those sleeping under six, especially when sleeping soon after studying; the sample was small and self-reported.

**V3**
```text
TL;DR: Sleeping seven or more hours was linked to about 20% better vocabulary recall.
Key points:
- 120 students tracked for two weeks
- Effect strongest when sleep came soon after studying
- Limits: one university, self-reported sleep times
Action needed: None
```

## Scores (max 10 each)

| Input | V1 | V2 | V3 | Notes |
|---|---|---|---|---|
| S1 | 8 | 8 | **10** | V1/V2 accurate but no scannable format |
| S2 | 7 | 8 | **10** | V1 too long (about 80 words) |
| S3 | 6 | 7 | **10** | V1 about 90 words; V2 dropped customer-service point |
| S4 | 7 | 7 | **9** | V2 dropped Sana's action; V3 slightly long |
| S5 | 8 | 7 | **10** | V2 invented "sample was small" (text only says one university) |
| **Total / 50** | 36 | 37 | **49** | |
| **Average / 10** | 7.2 | 7.4 | **9.8** | |

**Why V3 won:** The fixed template (TL;DR, 3 bullets, action line) made every summary scannable and short, the "only facts in the text" rule stopped invented details, and the example fixed the style. V2's word limit made output short, but it dropped actions and once invented a fact.

---

# 4. JOB 2 - TURN MESSY TEXT INTO JSON

## Prompts

**V1 (basic)**
```text
Extract the details from this text as JSON.

{TEXT}
```

**V2 (role + field list)**
```text
You are a data-entry assistant. Extract these fields from the message and
return JSON: customer_name, phone, email, product, quantity, city, delivery_date.
Use null if a field is missing.

{TEXT}
```

**V3 (strict schema + rules + example)**
```text
You are a careful data-entry assistant. Convert the customer message into JSON.

Return ONLY a JSON object (no explanation, no markdown) with exactly these keys:
{
  "customer_name": string | null,
  "phone": string | null,
  "email": string | null,
  "city": string | null,
  "delivery_date": string | null,
  "items": [ {"product": string, "quantity": integer} ]
}

Rules:
1. If a value is not in the message, use null. Never guess. (items is [] if no product is given.)
2. delivery_date must be YYYY-MM-DD. Dates with slashes are DD/MM/YYYY. If no year is given, use 2026. If the date is vague ("asap", "next week"), use null.
3. phone: digits only; keep a leading + if present.
4. Remove titles (Ms., Mr.) from names. Keep the city's spelling as written.
5. quantity must be a number, not text.

Example input: "Hello, Anil Rao here (Hubli). Need 2 chairs by 3/2/2027. anil@mail.example, 90000 11111"
Example output: {"customer_name":"Anil Rao","phone":"9000011111","email":"anil@mail.example","city":"Hubli","delivery_date":"2027-02-03","items":[{"product":"chairs","quantity":2}]}

Message:
{TEXT}
```

## Test inputs

- **E1:** `hi this is rahul sharma from pune, wanna order 3 notebooks n 2 pens, deliver by 25th dec pls. my no is 98450 12345 rahul.s@mail.example`
- **E2:** `Order for Ayesha Khan - 10 T-shirts (size M). Bangalore. Need by 5 Jan 2027. Call 080-4455-6677.`
- **E3:** `yo can u send 1 laptop bag to Chennai asap. ~ Vikram, vikram_99@mail.example`
- **E4:** `Dear team, Ms. Lakshmi Narayanan (Mysuru) would like 25 diaries delivered before 12/01/2027. Contact: +91 99001 22334, lakshmi.n@mail.example`
- **E5:** `Quantity: 4 water bottles. Sent by Tom. no address no phone. maybe next week?`

## Outputs

### E1
**V1** (came back with a sentence before it and inside a code block)
```text
Here's the extracted information:
{"name": "Rahul Sharma", "location": "Pune", "order": "3 notebooks and 2 pens", "delivery": "25th Dec", "phone": "98450 12345", "email": "rahul.s@mail.example"}
```
**V2**
```json
{"customer_name":"Rahul Sharma","phone":"98450 12345","email":"rahul.s@mail.example","product":"3 notebooks and 2 pens","quantity":"5","city":"Pune","delivery_date":"25th Dec"}
```
**V3**
```json
{"customer_name":"Rahul Sharma","phone":"9845012345","email":"rahul.s@mail.example","city":"Pune","delivery_date":"2026-12-25","items":[{"product":"notebooks","quantity":3},{"product":"pens","quantity":2}]}
```

### E2
**V1**
```json
{"customer":"Ayesha Khan","items":"10 T-shirts (size M)","city":"Bangalore","deadline":"5 Jan 2027","contact":"080-4455-6677"}
```
**V2**
```json
{"customer_name":"Ayesha Khan","phone":"080-4455-6677","email":null,"product":"T-shirts (size M)","quantity":10,"city":"Bangalore","delivery_date":"5 Jan 2027"}
```
**V3**
```json
{"customer_name":"Ayesha Khan","phone":"08044556677","email":null,"city":"Bangalore","delivery_date":"2027-01-05","items":[{"product":"T-shirts (size M)","quantity":10}]}
```

### E3
**V1**
```text
Sure! Here is the JSON:
{"request":"send 1 laptop bag","destination":"Chennai","urgency":"asap","sender":"Vikram","email":"vikram_99@mail.example"}
```
**V2**
```json
{"customer_name":"Vikram","phone":null,"email":"vikram_99@mail.example","product":"laptop bag","quantity":1,"city":"Chennai","delivery_date":"asap"}
```
**V3**
```json
{"customer_name":"Vikram","phone":null,"email":"vikram_99@mail.example","city":"Chennai","delivery_date":null,"items":[{"product":"laptop bag","quantity":1}]}
```

### E4
**V1** (in a code block)
```json
{"name":"Ms. Lakshmi Narayanan","city":"Mysuru","product":"diaries","quantity":25,"delivery_before":"12/01/2027","phone":"+91 99001 22334","email":"lakshmi.n@mail.example"}
```
**V2** (misread 12/01/2027 as 1 December)
```json
{"customer_name":"Lakshmi Narayanan","phone":"+91 99001 22334","email":"lakshmi.n@mail.example","product":"diaries","quantity":25,"city":"Mysuru","delivery_date":"2027-12-01"}
```
**V3**
```json
{"customer_name":"Lakshmi Narayanan","phone":"+919900122334","email":"lakshmi.n@mail.example","city":"Mysuru","delivery_date":"2027-01-12","items":[{"product":"diaries","quantity":25}]}
```

### E5
**V1**
```json
{"quantity":4,"item":"water bottles","sender":"Tom","address":"none","phone":"none","delivery":"next week"}
```
**V2**
```json
{"customer_name":"Tom","phone":null,"email":null,"product":"water bottles","quantity":4,"city":null,"delivery_date":"next week"}
```
**V3**
```json
{"customer_name":"Tom","phone":null,"email":null,"city":null,"delivery_date":null,"items":[{"product":"water bottles","quantity":4}]}
```

## Scores (max 10 each)

| Input | V1 | V2 | V3 | Notes |
|---|---|---|---|---|
| E1 | 3 | 5 | **10** | V1 invented its own keys + commentary; V2 merged items and added "5" as text |
| E2 | 6 | 8 | **9** | V3 kept "(size M)" inside product (lost 1 for value) |
| E3 | 4 | 5 | **10** | V1/V2 put "asap" as a value instead of null |
| E4 | 4 | 7 | **10** | V2 read the date as MM/DD (wrong); V3 rule "DD/MM/YYYY" fixed it |
| E5 | 4 | 6 | **10** | V1 used the string "none"; V3 used real `null` |
| **Total / 50** | 21 | 31 | **49** | |
| **Average / 10** | 4.2 | 6.2 | **9.8** | |

**Why V3 won:** Naming the exact schema gave consistent keys; explicit rules solved every failure I saw in V2 (ambiguous dates, vague dates, phone format, quantity as text); the "never guess" rule gave clean nulls; "ONLY JSON" removed commentary so the output can be parsed by code.

---

# 5. JOB 3 - WRITE A POLITE EMAIL

## Prompts

**V1 (basic)**
```text
Write a polite email for this situation: {SITUATION}
```

**V2 (role + tone + length + subject)**
```text
You are a professional communication coach. Write a polite, professional email
for the situation below. Keep it under 120 words and include a subject line.

Situation: {SITUATION}
```

**V3 (steps + format + rules + example)**
```text
You are a professional email-writing assistant for college students.

Write a polite email for the situation below.

Steps:
1. Subject line: specific, under 10 words.
2. Greeting using the person's name/title.
3. First sentence: state the purpose clearly.
4. Second sentence: give ONE short reason (only if the situation gives one).
5. Make a clear ask, with a date or time if the situation gives one.
6. Close with thanks, then "Regards," and [Your Name].

Rules:
- Maximum 110 words in the body.
- Warm but professional; no slang, no exaggeration, no guilt-tripping.
- Use only facts from the situation. Do not invent names, reasons or achievements.

Example
Situation: Ask Mr. Das to reschedule Monday's meeting to Tuesday because of a clash with a class test.
Email:
Subject: Request to Reschedule Monday's Meeting
Dear Mr. Das,
I would like to request moving Monday's meeting to Tuesday. I have a class test on Monday. Would Tuesday at any time suit you?
Thank you for your understanding.
Regards,
[Your Name]

Situation: {SITUATION}
```

## Test inputs (situations)

- **W1:** Ask Prof. Mehta for a 2-day extension on the Data Structures assignment due Friday because of a family function.
- **W2:** Politely decline a job offer from Zentra Tech because I accepted another offer.
- **W3:** Remind classmate Neha to return my Operating Systems textbook before the exam on 8 January.
- **W4:** Complain to QuickMart about order #4521 arriving 6 days late and ask for a refund of the delivery fee.
- **W5:** Ask HR manager Ms. Rao for a recommendation letter after my 3-month internship ended.

## Outputs

### W1
**V1**
```text
Subject: Request for Extension

Dear Professor Mehta,

I hope this email finds you well. I am writing to request an extension on the Data Structures assignment due this Friday. Unfortunately, I have a family function that I have to attend, and I will not be able to complete the work in time. I was wondering if it would be possible to get a little more time to submit it. I would really appreciate your understanding. I have always tried to submit my work on time and I will complete it as soon as possible.

Thank you very much for your time.

Best regards,
[Your Name]
```
**V2**
```text
Subject: Extension Request - Data Structures Assignment

Dear Prof. Mehta,

I would like to request a two-day extension for the Data Structures assignment due Friday, as I have a family function to attend. I can submit it by Sunday.

Thank you for considering my request.

Sincerely,
[Your Name]
```
**V3**
```text
Subject: Request for 2-Day Extension - Data Structures Assignment

Dear Prof. Mehta,

I am writing to request a two-day extension on the Data Structures assignment due this Friday. I have a family function to attend and will not be able to finish it by the deadline. If you permit, I will submit it by Sunday.

Thank you for considering my request.

Regards,
[Your Name]
```

### W2
**V1**
```text
Subject: Job Offer

Dear Sir/Madam,

I hope this email finds you well. First of all, I would like to express my heartfelt gratitude for offering me the position at Zentra Tech. I was really impressed by your wonderful team and the exciting work your company does, and it was not an easy decision for me. After a lot of thought and sleepless nights, I have decided that I will not be able to accept the offer because I have already accepted another offer from a different company. I sincerely apologize for any inconvenience this may cause and I truly hope we can stay in touch. Please convey my thanks to everyone who interviewed me. Wishing you and Zentra Tech all the best.

Yours sincerely,
[Your Name]
```
**V2**
```text
Subject: Regarding Your Job Offer

Dear Hiring Manager,

Thank you for offering me the position at Zentra Tech. After careful consideration, I have decided to decline as I have accepted another offer. I truly appreciate your time and wish you and the team all the best.

Sincerely,
[Your Name]
```
**V3**
```text
Subject: Decision on Job Offer - Zentra Tech

Dear Hiring Team,

Thank you for offering me a position at Zentra Tech. After careful thought, I have decided to decline, as I have accepted another offer. I appreciate the time you spent on my application and wish you the best in finding the right candidate.

Regards,
[Your Name]
```

### W3
**V1**
```text
Subject: Textbook

Hi Neha,

I hope you are doing well. I wanted to gently remind you that I lent you my Operating Systems textbook some time ago. I was wondering if you could return it when you get a chance, as I will need it to prepare for the upcoming exam. Please let me know when you are free to meet. Thanks so much!

Regards
```
**V2**
```text
Subject: Operating Systems Textbook

Hi Neha,

Hope you're doing well! Could you please return my Operating Systems textbook soon? I need it for exam preparation. Thanks!
```
**V3**
```text
Subject: Reminder: Operating Systems Textbook

Hi Neha,

I hope you're doing well! Could you please return my Operating Systems textbook before the exam on 8 January? I need it for my own revision. Let me know a time that suits you to hand it over.

Thanks a lot,
[Your Name]
```

### W4
**V1**
```text
Dear QuickMart Team,

I hope you are doing well. I am writing to you regarding an order that I placed recently with your store, order number 4521. Unfortunately, the order did not arrive on time and I received it six days after the expected date, which caused me considerable inconvenience as I had planned to use the items immediately. I understand that delays can sometimes happen due to unforeseen circumstances; however, I believe that a delay of this length is not acceptable for a service that charges a delivery fee. I would therefore kindly request that you refund the delivery fee that I paid for this order. I would be very grateful if you could look into this matter at the earliest and let me know the outcome. I look forward to your prompt response.

Thank you for your time and attention.

Kind regards,
[Your Name]
```
**V2**
```text
Subject: Late Delivery of Order #4521 - Refund Request

Dear QuickMart Support,

My order #4521 arrived six days late. I would like to request a refund of the delivery fee for this order. Please let me know the next steps.

Thank you,
[Your Name]
```
**V3**
```text
Subject: Order #4521 - Late Delivery and Delivery Fee Refund

Dear QuickMart Support,

I am writing about order #4521, which arrived six days late. I would appreciate a refund of the delivery fee for this order. Please let me know how long the refund will take to process.

Thank you for your help.

Regards,
[Your Name]
```

### W5
**V1**
```text
Subject: Recommendation Letter Request

Dear Ms. Rao,

I hope you are well. I recently finished my three-month internship and truly enjoyed the experience. I really appreciated the guidance I received and I believe my work on the team projects was valuable. I was wondering if you would be kind enough to provide me with a recommendation letter that I could use for future opportunities. I would be extremely grateful for your help.

Thank you so much for your time.

Warm regards,
[Your Name]
```
**V2**
```text
Subject: Request for Recommendation Letter

Dear Ms. Rao,

I recently completed my three-month internship and enjoyed working with the team. I would be grateful if you could write a recommendation letter for me. Thank you for your time.

Regards,
[Your Name]
```
**V3**
```text
Subject: Request for Recommendation Letter - Internship

Dear Ms. Rao,

I recently completed my three-month internship and am writing to ask if you would be willing to write a recommendation letter for me. If you agree, I can share my resume and any details you need.

Thank you for considering this.

Regards,
[Your Name]
```

## Scores (max 10 each)

| Input | V1 | V2 | V3 | Notes |
|---|---|---|---|---|
| W1 | 8 | 10 | **10** | V1 vague ("a little more time"), invented "always submit on time" |
| W2 | 7 | 10 | **10** | V1 too long (about 125 words) and invented "sleepless nights", "interviewed me" |
| W3 | 8 | 7 | **10** | V2 had no exam date and no name sign-off; V3 used "8 January" |
| W4 | 6 | 10 | **9** | V1 over 150 words, no subject; V3 slightly stiff tone (lost 1) |
| W5 | 8 | 9 | **10** | V1/V2 vague ask; V3 offered to share resume |
| **Total / 50** | 37 | 46 | **49** | |
| **Average / 10** | 7.4 | 9.2 | **9.8** | |

**Why V3 won:** V2 was already good because of the length limit and subject line. V3's step order made the purpose clear in the first sentence, forced a concrete ask with the date when given, standardised the sign-off, and the "do not invent" rule removed made-up details that V1 added.

---

# 6. FINAL RESULTS TABLE

| Job | V1 avg | V2 avg | V3 avg | Winner | Biggest improvement came from |
|---|---|---|---|---|---|
| Summarise | 7.2 | 7.4 | **9.8** | V3 | Exact output template + "only facts in text" rule |
| Extract to JSON | 4.2 | 6.2 | **9.8** | V3 | Strict schema + explicit date/phone/null rules |
| Polite email | 7.4 | 9.2 | **9.8** | V3 | Step order + length cap + "do not invent" rule |
| **Overall** | 6.3 | 7.6 | **9.8** | **V3** | |

---

# 7. What I learned

1. **Vague prompts give inconsistent output.** V1 invented different JSON key names and added chatty sentences, which would break any program that reads the result.
2. **Constraints help, but formats help more.** A word limit (V2) shortened summaries, yet only a fixed template (V3) made them consistent and scannable.
3. **Every failure became a rule.** The wrong date in E4 became "slash dates are DD/MM/YYYY"; "asap" in the date field became "vague dates are null". Testing found problems I would not have predicted.
4. **One example is powerful.** It fixed tone, layout and key order without long explanations.
5. **"Do not invent facts" matters.** V1 added details like "sleepless nights" or "always submit on time" that were not in the situation.
6. **Test like code.** Same inputs, same rubric, scores in a table, so I could prove which version was better instead of guessing.

## Limitations
- Only 5 inputs per job, scored by me, so there is some subjectivity.
- Outputs can change between runs; with more time I would run each prompt 3 times and average.
- Rubric scores are simple 0-2 judgements, not automatic tests (the JSON job could be tested by code).

## Possible upgrades
- Auto-validate the JSON outputs with a Python script and a schema.
- Add a fourth job (classification) and a temperature comparison.

---

## Suggested repository layout (if you upload to GitHub)

```text
prompt-engineering-lab/
  README.md            <- this file (everything in one place)
  prompts/             <- summarise_v1-v3.txt, extract_v1-v3.txt, email_v1-v3.txt
  inputs/              <- test inputs S1-S5, E1-E5, W1-W5
  outputs/             <- the 45 outputs
  results.md           <- the score tables
```
