# Adjoa's Kitchen Staff Handbook

Written for the people who run Adjoa's Kitchen day to day. No AI knowledge needed.

The toolkit helps with the repetitive parts of the business: reading customer messages, writing quotes, and planning posts. One rule matters most: the assistants only draft. You read every result, and you decide before anything reaches a customer.

## The parts at a glance

- Front Desk: one web page with four buttons. This is the only page you open.
- Intake Assistant: turns a customer message into a clean 11-line record.
- Production Assistant: turns that record into a draft quote.
- Marketing Assistant: turns one dish or news item into a week of posts with picture ideas.
- Enquiry form and records sheet: customers fill in a form, and a tidy row appears in a spreadsheet. The customer gets a thank-you email.

## Before you start

You need the Front Desk link: [Front Desk link]. Keep the group account email and passwords in a password manager. Never type passwords into this handbook.

Accounts behind the toolkit: Botpress (the three assistants), Make (the enquiry automation), Google (the form, the sheets, and Gmail), Google AI Studio (the key the automation uses), Lovable (the Front Desk page), and Canva (the logo). All were opened with [group account email].

## Daily use

### Understand a customer message (card 1)

1. Copy the customer's message exactly as sent. English, Pidgin, and Twi are all fine.
2. Paste it into the Intake Assistant. Send one customer at a time.
3. Read the record. It always has the same 11 lines: Customer Name / Contact, Event Date and Time, Event Type, Guest Count, Menu Items Requested, Dietary Restrictions or Allergies, Delivery or Pickup, Budget, Missing Information, Flag for Adjoa, and Original Message.
4. Missing Information holds questions to send the customer. Flag for Adjoa holds anything that needs Adjoa's own decision, such as a cake, a special request, or a price question.

The assistant is built never to guess. If a month, a number, or a name was not given, it says so.

### Write a quote (card 2)

1. Paste the whole record from card 1, all 11 lines.
2. Read the quote. It lists each item with a quantity and line price, any delivery fee, the total, and the 50% deposit.
3. Check every price against the price list before you send. You send the quote yourself.

Three messages need your action. Cannot finalize quote means details are missing, so go back to the customer. Note for Adjoa means the order is below the minimum, and you decide. Pending Adjoa's confirmation means the item has no price, so you price it yourself.

### Plan a week of posts (card 3)

1. Tell the assistant about one dish or one announcement. Give the facts you want used, such as the price and the minimum number of guests.
2. Read the seven posts. They cover WhatsApp, Facebook, and Instagram, and each has a picture idea.
3. Copy the posts you like. Paste a picture idea into an image tool (Gemini, Leonardo.ai, or Bing Image Creator) to make the image.

Check each image before use. Look for garbled letters, a face, and a watermark. The assistant uses only the prices and offers you give it. If your message is too vague, it asks what you want to promote.

### Enquiry form (card 4)

1. Send the customer the form link: [Enquiry form link].
2. Their answers appear in the sheet called Form_Responses, the raw copy.
3. A cleaned row appears in the sheet called Adjoa's Kitchen Structured Intake Records. Columns: Customer Name, Contact, Email, Event Date, Event Type, Guest Count, Menu Items, Dietary Restrictions, Delivery or Pickup, Additional Notes, Status, and Flags.
4. Check the Status column each day. A row marked needs_review has something missing or unreadable. Read Flags and follow up by phone.

If the customer gave an email address, they receive a thank-you message. A row with no email is still saved. Only the email is skipped.

## How it was set up

These settings must stay as they are. Changing them caused real faults during testing.

In Botpress, every assistant has Memory off, Escalation off, an empty Greeting box, and an empty Playbooks list. Botpress creates playbooks on its own when you describe an agent in the idea box. They quietly overrode our rules until we deleted them. The Production Assistant holds the price list in its Knowledge section and has web search off.

In Make, one scenario runs every 15 minutes. It has five steps: watch the Google Form, extract the details with Gemini 3.5 Flash Lite, split the answer into fields, add a row to the records sheet, and send the thank-you email through Gmail. A filter in front of Gmail lets the email through only when an address exists. The six extra switches on the Gemini step are all set to No.

## When something breaks

- An assistant greets you, chats, or asks questions instead of giving a clean record: open its Instructions in Botpress and check Memory, Escalation, Greeting, and Playbooks. Publish, then start a new session.
- A quote total looks wrong: do not send it. Check the price list and tell Adjoa.
- A chat window stops answering or shows a limit: the free plan has a cap. Open Usage in Botpress and read the limit.
- No new rows in the records sheet: check that the Make scenario is switched on, then open the run history and look for a red step. Make can switch a scenario off after repeated errors.
- Make shows insufficient authentication scopes on Gmail: delete the Gmail connection and add it again, ticking both permissions Google offers.
- Make shows Missing value of required parameter to: a customer left the email blank or unreadable. The row is saved, so follow up by phone.
- The Gemini step fails or says a model is unavailable: Google retires model names often. Open the step and choose the current Flash-Lite model.
- A connection says Failed to load data: create a fresh connection. For Gemini, copy a new key from Google AI Studio.
- Thank-you emails land in spam: ask customers to check spam and mark the message as not spam.

## Known limitations

- All data is test data. Adjoa's Kitchen is a fictional client.
- The free Botpress plan shows a counter of 25 conversations. We did not confirm how often it resets.
- When staff open an assistant, they see a Botpress chat window.
- The form has no field for the event time.
- Twi and Pidgin were tested on a small set of sample messages only.
- The marketing images are generated, not photographs of real dishes.
- Anyone with an assistant link or the Front Desk link reaches the assistants. Share links only with staff.
- A Gmail connection needs renewing about every year.

## Logged data sources

- Price list and sample quotes: written by Group 12 as placeholder data, not real prices.
- Sample customer enquiries in English, Pidgin, and Twi: invented by the team for testing.
- Test form submissions and test rows: typed by team members.
- Brand images: generated with Gemini, Leonardo.ai, and Bing Image Creator from prompts the team wrote. The logo was designed in Canva.
- Product facts checked online: how Gemini Gems are shared (Google Workspace Updates, September 2025), which Gemini models are retired (Google's Gemini API changelog), and how to rename a Botpress agent (Botpress documentation).

## Brand quick reference

Deep Green #1F4D36, Fresh Green #3C7A5A, Warm Gold #CBA135, Cream #FAF6EE, Charcoal #22281F. Use the gold logo on dark green and the green logo on cream or white.
