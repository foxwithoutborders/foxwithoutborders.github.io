---
layout: page
title: About
permalink: /about/
description: "Who Yvan Fox is, how the notes on this site are written and checked, how you may reuse the text under CC BY 4.0, and how to get in touch."
---

**Yvan Fox** travels overland, slowly and on a budget, for nature, a little culture and the
people met on the way. After a long motorcycle journey through Latin America the impression
stayed that people are, after all, much the same everywhere. This site sets out to test that.

## What you will find here

- Planning notes: vehicle choice, conversion, paperwork, costs.
- Country notes: what the rules say and what actually happened at the border, each with a date.
- Trip reports, published with a delay.

## How the information is made

Much of the technical writing is drafted with the help of AI assistants from research notes,
then checked and approved by Yvan before it goes online. Rules change: always check the
dates on each note and confirm with the official source before you travel.

## Not affiliated

Fox Without Borders is a personal travel project. It has no connection with Médecins Sans
Frontières / Doctors Without Borders or any other organisation.

## Licence

- **Text** on this site is free to reuse under
  [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/):
  share and adapt it, also commercially, as long as you credit "Fox Without Borders / Yvan Fox"
  with a link to this site.
- **Photos and videos** are © Yvan Fox, all rights reserved. Please ask before using them.

## Contact

Questions that other travellers might also have are best asked in my threads on
[Horizons Unlimited](https://www.horizonsunlimited.com/hubb/ride-tales/medell-n-ushuaia-back-250-a-106984)
or [ADVrider](https://www.advrider.com/f/threads/medell%C3%ADn-to-ushuaia-and-back-on-a-v-strom-250-sx-jul%E2%80%93dec-2026.1871369/),
so the answer helps others too. For anything else, use this form:

<form id="contact-form" action="https://formspree.io/f/mnpvvzor" method="POST">
  <p>
    <label for="contact-name">Your name</label><br>
    <input type="text" id="contact-name" name="name" required style="width: 100%; max-width: 30em;">
  </p>
  <p>
    <label for="contact-email">Your email (so I can reply)</label><br>
    <input type="email" id="contact-email" name="email" required style="width: 100%; max-width: 30em;">
  </p>
  <p>
    <label for="contact-message">Message</label><br>
    <textarea id="contact-message" name="message" rows="7" required style="width: 100%; max-width: 40em;"></textarea>
  </p>
  <input type="text" name="_gotcha" style="display: none;" tabindex="-1" autocomplete="off">
  <p><button type="submit">Send</button></p>
  <p id="contact-status" role="status"></p>
</form>

<script>
  // Send the form without leaving the page, then empty it (Formspree AJAX, all plans).
  // Without JavaScript the form still works the normal way.
  (function () {
    var form = document.getElementById("contact-form");
    var status = document.getElementById("contact-status");
    var button = form.querySelector("button[type=submit]");
    form.addEventListener("submit", function (event) {
      event.preventDefault();
      button.disabled = true;
      status.textContent = "Sending…";
      fetch(form.action, {
        method: "POST",
        body: new FormData(form),
        headers: { "Accept": "application/json" }
      }).then(function (response) {
        if (response.ok) {
          form.reset();
          status.textContent = "Thank you, your message has been sent.";
        } else {
          status.textContent = "Sorry, the message could not be sent. Please try again later.";
        }
      }).catch(function () {
        status.textContent = "Sorry, the message could not be sent. Please check your connection and try again.";
      }).then(function () {
        button.disabled = false;
      });
    });
  })();
</script>

The form is run by Formspree, which passes your message on to me by email.

## Visitor statistics

The site counts visits with [GoatCounter](https://www.goatcounter.com/), which doesn't use cookies.
