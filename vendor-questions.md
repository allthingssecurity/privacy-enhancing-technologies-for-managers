# Questions to ask your vendor

Every vendor question from chapters 3 to 10 of the book, merged and without repeats, grouped by the tool they test. Send them in
writing with a reply date about four weeks out, and follow any loose answer with a call from someone technical. A
good answer is a fact, a document, a test report or a date. Treat "privacy-preserving" as a claim until the supplier
says which door it guards, from whom, and what you must still rely on.

**Any product**

1. **Which of the five doors does your product guard? Does it keep out your own staff and your cloud provider?**
   *Good:* the door, and who is kept out. *Worrying:* "it protects your data end to end".
2. **What must we still rely on for the protection to hold, and who checks it?** *Good:* a named party (a chip
   maker, a go-between, a setting) and how often it is checked. *Worrying:* "nothing, it's secure by design".
3. **What leaves, to whom, and what stops a small answer from pointing at one person?** *Good:* a smallest group
   size and a named person who checks results. *Worrying:* "only totals leave".
4. **Who tested it from outside? Can we read the report, with the number of findings and how many were fixed?**
   *Good:* a tester, a date and the counts. *Worrying:* a badge, and no report.
5. **Who holds the keys to our data, and can we hold them ourselves?** *Good:* we do, or a named post apart from the
   people who analyse the data. *Worrying:* "our support team, for convenience".
6. **Which of your staff can see our rows? What record do you keep of who saw what and when, and can our auditor read
   it without your help?** *Good:* named roles and a log we can export. *Worrying:* "on request".
7. **When the contract ends, what happens to our data, our keys and any model trained on them? What written proof of
   deletion do you give, by what date?** *Good:* a date and a certificate in the contract. *Worrying:* "per our
   standard retention policy".

**The reading room and the referee's room (chapter 3)**

8. **Which of the five checks (person, project, room, data, results) do you carry out, and which stay with us?**
   *Good:* the split, in writing. *Worrying:* "we're fully compliant".
9. **Who checks results before they leave, and how long did a check take on average last year?** *Good:* trained
   checkers and a number of days. *Worrying:* "results are checked automatically".
10. **What stops a partner asking the same question many ways? Who can change the rules, and is every change logged
    where we can read it?** *Good:* a limit, and both sides sign a change. *Worrying:* "the defaults are fine".

**The coin toss and the privacy budget (chapter 4)**

11. **Where is the noise added: on the person's device, on your servers, or to the published results?** *Good:* one
    plain answer. *Worrying:* "the data is anonymised first".
12. **What is the total privacy budget for each set of records, where is each spend recorded, and what happens when
    it runs out?** *Good:* a total that carries over when the same people are counted again, and publishing stops.
    *Worrying:* a budget that renews each day or year by itself.
13. **At our settings, how far off is a count of 10, and a count of 1,000?** *Good:* figures for both. *Worrying:*
    "the error is negligible".
14. **If we had to stop adding noise, as the US Census Bureau now must, could we publish the same tables another
    way?** *Good:* yes, and how. *Worrying:* no way back.

**Stand-ins (chapter 5)**

15. **What look-alike test do you run before a copy leaves, what counts as too close, and can we see the report?**
    *Good:* the test, the threshold, our report, and the copy still handled as personal data. *Worrying:* "it
    passed, so it's anonymous".
16. **How do you handle the rarest records? Can you add noise while generating, and what does that cost in
    accuracy?** *Good:* rare records left out or grouped, and a measured cost. *Worrying:* "generated like the rest".
17. **Where does your software learn from our records, who sees them while it does, and what happens to the trained
    generator?** *Good:* inside our systems, then deleted. *Worrying:* you keep it and can run it without us.
18. **Will you put in the contract that the copy is never called "anonymous", in our files or your marketing?**
    *Good:* yes. *Worrying:* the word stays on the slide.

**The travelling teacher (chapter 6)**

19. **What leaves each site during training? Show us one real update, and say what is in it.** *Good:* a sample and
    a plain description. *Worrying:* "only model weights, never data".
20. **Are the updates added up before your server can read any one? Do you add noise to them or to the total, how
    much, and who sets it?** *Good:* both, a named method and an owner. *Worrying:* the server sees each site's
    update.
21. **What is the smallest number of patients a site may train on in a round, and what happens below it?** *Good:*
    a number and a rule. *Worrying:* no minimum.
22. **What must each site install and run, and who patches it?** *Good:* a list and an owner. *Worrying:* "your IT
    team will manage it".

**The room with no windows and the locked glovebox (chapter 7)**

23. **Which chips does the room run on, whose signature is on its certificate, and does it rest on more than one
    hardware maker?** *Good:* named chips and makers. *Worrying:* "it's in a secure enclave".
24. **Can our own software check the certificate before every run, and does a failed check stop the job?** *Good:*
    yes, with the setting and the log shown. *Worrying:* "we check it for you".
25. **In which data centres will our data run, who can physically reach the servers, and how would you notice a part
    added to one?** *Good:* named sites and access rules. *Worrying:* "physical attacks are out of scope".
26. **How many days do you take to apply a chip maker's security fix, and will you tell us when it's done?** *Good:*
    a number and a notice. *Worrying:* "as part of normal maintenance".
27. **For the maths-only method: how much slower is it on a job like ours, measured, and who rebuilds the model?**
    *Good:* a measured figure and a named team. *Worrying:* "performance is improving fast".

**The sealed ballot count and the mutual tick (chapter 8)**

28. **Who runs each counting computer, and how many would have to work together to read one organisation's data?**
    *Good:* separate named parties, a number, and a contract that stops them comparing notes. *Worrying:* one firm
    runs all of them.
29. **When we match lists, does either side learn the overlap, or only a count?** *Good:* a count-only option.
    *Worrying:* "only the matches are shared".
30. **What stops a partner from planting names in its list to find out who is on ours?** *Good:* a named control.
    *Worrying:* "partners are trusted".
31. **How long does one run take on our volumes, and what does it cost a year, set against a trusted go-between?**
    *Good:* both figures, side by side. *Worrying:* no comparison.

**The bouncer (chapter 9)**

32. **Which one fact does your proof show, and what else does the checker receive?** *Good:* one fact and the
    issuer's signature. *Worrying:* "a minimal set of attributes".
33. **Who issues the credential, and how does the issuer know the fact is true?** *Good:* a named issuer that holds
    the record. *Worrying:* the person types it in.
34. **Does the issuer learn where and when a credential was used, for example when the checker asks if it is still
    valid?** *Good:* no, and how. *Worrying:* "only for fraud checks".
35. **Is every proof made fresh for each check, so that a copy can't be used again?** *Good:* yes. *Worrying:* the
    same proof works twice.
36. **Which wallets and phone apps in the UK hold your credentials today, and by what date will others? Which method
    on Ofcom's list of highly effective age checks does yours match?** *Good:* names, dates and a method on the list.
    *Worrying:* "when the market is ready".
