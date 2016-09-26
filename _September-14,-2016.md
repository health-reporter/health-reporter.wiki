# 1
[14/09/2016 12:55:56] sander sats: hey! I talked to Rain from the other group and he told me that appraiser (user) shouldn't be recorded. But you told me that it should... so which is it?

[14/09/2016 15:03:34] narbeshuber: The appraiser's name must be recorded. The company needs to know who did the health assessment for a particular client on a particular date.

[14/09/2016 15:04:10] narbeshuber: I'm sure Rain knows this. In fact, he called it "Logging", which is a good term for it.

# 2
[14/09/2016 12:56:13] Anna Bass: Hello Thomas. We've talked to the Android team and they said that you said that we do not have to worry about the appraisers since they change all the time. But to us, you've said that we need them for the purpose of logging

[14/09/2016 12:56:55] Anna Bass: So do we keep them or not?

[14/09/2016 12:57:39] Anna Bass: What's your final word on this?

[14/09/2016 15:07:09] narbeshuber: Yes, the appraisers change all the time. That's why the company needs to know who collected the data for a specific appraisal.

[14/09/2016 15:08:39] narbeshuber: I was hoping for an update of your database layout. (The pdf that Rain gave me.)

[14/09/2016 15:09:39] narbeshuber: The database structure I saw has a few issues.

[14/09/2016 19:11:44] Anna Bass: yeah, we're currently working on it

[14/09/2016 19:11:58] Anna Bass: I'll send it to you as soon as we finish fixing it

[14/09/2016 21:25:13] narbeshuber: The issue is with repeated information in two tables

[14/09/2016 21:25:56] narbeshuber: In the ratings table you're repeating the rating (words) and interpretation with every age range.

[14/09/2016 21:26:55] narbeshuber: In the appraisals table you're repeating appraiser and date for every test in the appraisal