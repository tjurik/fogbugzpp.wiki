![](https://download-codeplex.sec.s-msft.com/Download?ProjectName=fogbugzpp&DownloadId=208994)

# Project Description
A lightweight C++ wrapper around Fogbugz XML API. (including file attachment support - e.g. to add minidump/crash files)

There is a complete .NET wrapper for the XML API, but sadly no good wrapper or even samples for C++ until now.


This project was imported from Codeplex (https://fogbugzpp.codeplex.com/)

This project is intended to provide the ability to create cases in [Fogbugz](http://fogbugz.stackexchange.com/fogbugz-xml-api)- a defect tracking tool.  One of the capabilities of Fogbugz is to correlate the "same" defect from multiple sources - rather than create new cases it will append or ignore additional information based on preferences set in the cases. 

This correlation does not come "for free".  The developer must determine which defects are "the same". 

The following two URLs discuss "bucketing"/correlation and are good background. 

["Debugging in the (Very) Large: Ten Years of Implementation and Experience" - from Microsoft](http://www.sigops.org/sosp/sosp09/papers/glerum-sosp09.pdf)

[Bug Buddy](http://directory.fsf.org/project/bugbuddy/)

Additionally, these StackOverflow questions are related to the subject matter:

[How does Microsoft generate the Event ID for winqual events?](http://stackoverflow.com/questions/1278947/how-does-microsoft-generate-the-event-id-for-winqual-events)

[How do I get a string description of a Win32 crash while in Top level filter](http://stackoverflow.com/questions/2359263/how-do-i-get-a-string-description-of-a-win32-crash-while-in-top-level-filter-i-a)

[What is a good way to create a string for crash reporting Win32 C++ that reflects the cause of the crash?](http://stackoverflow.com/questions/4618765/what-is-a-good-way-to-create-a-string-for-crash-reporting-win32-c-that-reflects)

Some additional links that may be of use - especially for Windows developers:

[CrashRpt library](http://www.codeproject.com/KB/debug/crash_report.aspx)

[StackWalk code](http://win32.mvps.org/misc/stackwalk.html)

At this time the implementation of creating a "scout" description for Fogbugz is left as an exercise for the reader, but we hope to update this page with specific code to provide a reasonable first step/implementation of a "bucketing" algorithm.

We encourage feedback, comments and suggestions for solving this either generally or for specific cases. 