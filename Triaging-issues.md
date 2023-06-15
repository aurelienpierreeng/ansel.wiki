This page is written for people helping triaging issues on the issue Github tracker.

## Preamble

- Any project has limited resources, the difference between projects will be the threshold. 
- Any project should have clear goals. For Ansel, it is to manage, edit and export collections of RAW images on a desktop computer by an end-user who is not a CLI user but puts visual image quality above all else.
- Any project has overhead, that is actions requested to meet the goals, although they are not directly the goal and therefore should stay minimal. For Ansel, it is the maintenance of the website, documentation, servers, nightly-built packages, code cleanups, debugging, regression tests, cross-OS support, issues triaging, etc.
- Goals and overhead should be expressed in terms of __tasks__ to perform in order to __solve problems__ (issues),
- because of resource limitation, tasks have to be ordered depending on their priority. 

The following document aims at defining this priority.

Ansel was forked on Darktable because Darktable has no clear goal, no priority management, and the overhead is increasing every year.

## Defining good issues

I love the SMART approach. Each task should be:

- Specific _(ex: finding URI of pictures Ansel exported on the filesystem and open them)_
- Measurable _(ex: number of clicks/steps required, CPU time to perform the task on some target platform)_
- Actionnable/Achievable _(ex: can be integrated on current code base with only minor rewrites, needs only a few hundreds of lines of code)_
- Relevant/Reasonable _(ex: is part of a fairly-general photography workflow, would be used by a signicative part of users)_
- Time-bound _(ex: requires at most 70 man-hours)_.

A good issue is one that leads to a SMART task. For Ansel, that means issues focusing on a clearly-defined problem affecting a clearly-defined step of the picture editing workflow ("I have problems doing X because Y and I would like Z").

Questions and general discussions should happen on <https://community.ansel.photos>. 

Bad issues are:

- too broad _("automatize workflow", "improve UX")_,
- focusing on the means _("use neural network", "extend tone curve")_ instead of the goal _("mask the sky out", "control saturation selectively")_,
- out of scope _("port to Android", "switch to Qt", "switch to Vulkan")_
- affecting third-party libraries/projects _(Rawspeed, Libraw, Exiv2, Lensfun, GPhoto2, Gtk, etc.)_,
- too subjective _("please do things like that other software I used in the past and really like")_.