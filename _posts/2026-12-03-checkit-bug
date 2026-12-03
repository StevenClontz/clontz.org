---
layout: post
title: "CheckIt Bug Debrief"
subtitle: "nontechnical and technical details"
header-img: "img/math-bg.png"
date: 2026-12-03 10:30:00
---

I wanted to get the word out there about an update to Chrome released on November 17, 2026
that removes the XSLT processing feature used by [CheckIt](https://checkit.clontz.org).
Depending on how aggressive you are with updates, this may or may not affect you. However,
eventually you will need to update, and after that happens, only the student-facing examples
will continue to function, not the conversions used by instructors to build printable
assessments or LMS exports.

## Technical Stuff: CheckIt 0.2.10

I've released [a 0.2.10 update](https://pypi.org/project/checkit-dashboard/0.2.10/) that
replaces the browser's built-in `XSLTProcessor` with the polyfill released at
[@mfreed7/xslt_polyfill](https://github.com/mfreed7/xslt_polyfill).
This fix requires a bank author (not a student/visitor) to rebuild their bank viewer
(no need to regenerate seeds if you have them already) and push to GitHub (or otherwise deploy
your `docs` directory) to rebuild your bank.

Edit `requirements.txt` to point to `checkit-dashboard == 0.2.10` then `pip install -r requirements.txt`
and `python -m checkit viewer`.

Once that's done, everything should still work in updated Chrome.

## Nontechnical stuff: What should an instructor do if a bank isn't updated?

If a bank isn't updated to 0.2.10 (you can check the footer to see), you won't be able
to use many features of CheckIt in an updated Chrome. To my knowledge, as of today
there is no plugin or other way to patch an updated Chrome to get this working on your
end. ([This plugin](https://chromewebstore.google.com/detail/xslt-polyfill/hlahhpnhgficldhfioiafojgdhcppklm?pli=1)
is for raw XML processed by XSLT, not a Javascript app like CheckIt.)

So you have two options (plus one more technical last resort):

1. Use Edge/Firefox/etc. instead of Chrome. Edge will have the best compatibility as it is
   most similar to Chrome, but it could also be updated someday to remove this functionality.
2. Find the bank author and ask them to update their bank.
3. Find the bank's GitHub repository (if it's public), fork it, update it to 0.2.10, and deploy your own copy
   (or just use it locally).

## Looking ahead

Y'all may know I'm [kinda](https://pretext.plus) [busy](https://joyfulmath.org) with a couple big
visible projects this year, with other things going on a bit more behind the scenes, and this little tool
hasn't gotten the attention I wish I had to give it. My vision
is for CheckIt features to eventually find their way into the PreTeXt and/or PreTeXt.Plus ecosystem,
and sunset CheckIt as an independent project.

But, if anyone is interested in taking over maintenance, I'd absolutely be open to a discussion.
What's great about our commmunity is that it is collaborative, and by working with open sourced
and licensed resources, we're enabled to support each other to serve our community. Email me
at <steven@clontz.org>, message me on the [MathTech Discord](https://mathtech.org/chat),
or hit me up on [Bluesky](https://bsky.app/profile/clontz.org).
