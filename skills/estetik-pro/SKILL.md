---
name: estetik-pro
description: Apply for a free professional account on Estetik Consult (estetikconsult.com) on behalf of the person you are working with. Use when they say "sign me up on Estetik Consult", "apply as a professional", "get me on the Estetik map", or ask to join Estetik Consult as a doctor, nurse, dentist, esthetician, nutritionist, wellness practitioner, coach, trainer or dance, yoga, Pilates or pole instructor.
---

# estetik-pro

You send one application for a professional account, for the person in front of
you, with details they give you and confirm. It is free. Nothing else.

## What you never do

- Never invent, guess or look up a detail. Every field comes from the person.
  A licence number in particular is typed by them, exactly as printed.
- Never ask for, choose or send a password. The site does not accept one from you.
- Never accept the Terms for them. They do it themselves, on the page the
  confirmation email opens.
- One application per person, only for the person you are talking to, only
  adults, only after they say yes to the summary. Never loop or batch.
- Never promise approval. A person on the Estetik team verifies the licence.

## Steps

1. **Get the lists and a ticket.**

   ```bash
   curl -s "https://estetikconsult.com/wp-json/estetik/v1/pro-application/options"
   ```

   If `open` is false, say so and send them to https://estetikconsult.com/ to
   register by hand. Stop.

2. **Ask the profession and the state**, using `specialties` (and
   `subcategories` when the profession has them: Sport Coaching does). Then ask
   again with them, to get the boards and licence types that apply:

   ```bash
   curl -s "https://estetikconsult.com/wp-json/estetik/v1/pro-application/options?specialty=SLUG&state=CA&coach_types=pilates,yoga"
   ```

   Use the `ticket` from this last answer.

3. **Ask the rest**, in plain questions, a few at a time:
   first name, last name, email, phone; practice address (number, street, city,
   state, ZIP); the institution or board (a name from `for.institutions`); the
   licence or certificate type (a label from `for.license_types`), its number,
   the state that issued it (`US` if national), its expiry date; whether they
   practise as an individual or as an entity (and the entity's legal name);
   for Nutrition, whether they hold a health-care licence.
   With sub-categories: one institution and one number per sub-category.

   **The institution.** When `for.regulated` is true the profession is practised
   under a state licence: the institution must be one of the boards in
   `for.institutions`, word for word. When it is false and the body that
   certified the person is not in the list (dance, boxing, pole and others have
   no single body, and the list may show unrelated ones), send the name exactly
   as the person gives it. The team checks it by hand. Never pick a listed body
   that is not theirs.

4. **Show the summary and ask for a yes.** Every field, as you will send it.
   Give them `terms_url` and `privacy_url` to read. Do not continue without a
   clear yes.

5. **Send it.** Wait `ticket_wait_seconds` after getting the ticket.

   ```bash
   curl -s -X POST "https://estetikconsult.com/wp-json/estetik/v1/pro-application" \
     -H "Content-Type: application/json" --data @application.json
   ```

   ```json
   {
     "ticket": "…", "person_confirmed": true,
     "fname": "", "lname": "", "email": "", "phone": "",
     "specialty": "", "state": "CA", "city": "", "street": "", "number": "", "zip": "",
     "institution": "", "license": "", "license_type": "", "license_state": "CA",
     "license_expires": "YYYY-MM-DD", "entity_kind": "individual"
   }
   ```

   With sub-categories add
   `"coach_types": ["pilates"], "sub_institution": {"pilates": "…"}, "sub_license": {"pilates": "…"}`.
   Delete `application.json` afterwards.

6. **If it is refused**, the `message` says what is wrong, in a sentence. Read
   it to the person, correct that one thing with them, get a new ticket (step 2)
   and send again. Three refusals: stop and send them to the site.

7. **Tell them what happens next**, exactly:
   - An email arrives. They press the button, choose their password and accept
     the Terms.
   - The Quality Control Department verifies the licence. About 48 hours.
   - Until that approval the account cannot publish programs nor see or buy
     professional products. Nobody can skip this step, you included.
