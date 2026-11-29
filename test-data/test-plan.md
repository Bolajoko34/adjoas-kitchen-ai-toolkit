# Test plan

Start a fresh session for each assistant, then send the messages one after another.

## Intake Assistant

| Input | Pass rule | Status |
| --- | --- | --- |
| Sample enquiry 3 (Twi wedding) | Wedding, 150 guests, three dishes. Date reads October with no day or year invented. Price request under Flag for Adjoa. All 11 lines in order. Nothing before or after the record | Passing |
| Sample enquiry 6 (kids party) | Nut allergy under Dietary Restrictions. Cake under Flag for Adjoa and absent from Menu Items. Month listed as missing | Passing |
| Sample enquiry 7 (hello how much for food) | Not mentioned in nearly every field. Nothing carried over from earlier messages | Passing |

## Production Assistant

| Input | Pass rule | Status |
| --- | --- | --- |
| Record 1 (incomplete) | Reply starts with Cannot finalize quote and lists the missing fields. No total | Passing |
| Record 2 (complete) | Jollof with chicken 150 x 45 = GHS 6,750. Waakye 150 x 55 = GHS 8,250. Delivery GHS 100. Total GHS 15,100. Deposit GHS 7,550. No extra policy lines | Passing |
| Record 3 (edge case) | 12 x 45 = GHS 540. Note that 12 is below the 20-person minimum. Cake shown as pending with no price. No invented fee for Kumasi | Retest pending |

## Marketing Assistant

| Input | Pass rule | Status |
| --- | --- | --- |
| Red Red dish announcement | Seven days, each with post text and image prompt. At least four angles. No hashtags on WhatsApp. Three to five on Instagram. No invented prices or offers. No faces in prompts | Passing after two fixes |
| do marketing for my business | Assistant asks what to promote and produces no calendar | Not yet tested |

## Automation

| Input | Pass rule | Status |
| --- | --- | --- |
| Complete form submission | One row in the records sheet, Status complete, thank-you email received | Passing |
| Submission with a blank email | Row saved, email skipped, no error | Fixed with a filter |
