# 1

[17/09/2016 10:43:39] narbeshuber: I noticed that the rating_labels table has the rating field as TEXT. It should be INT.

[17/09/2016 10:44:49] narbeshuber: Is it clear that there are only 5 possible ratings (numbers) 0, 1, 2, 3, 4? And that each number has a corresponding color?

[17/09/2016 10:44:57] Anna Bass: yeah, you're right

[17/09/2016 10:45:01] Anna Bass: yes, absolutely

[17/09/2016 10:45:10] Anna Bass: just a little mistake slipped through

[17/09/2016 10:45:26] narbeshuber: Perhaps then there is no need for rating_labels table..

[17/09/2016 10:46:09] narbeshuber: Couldn't the rating "labels" (words and interpretation) be fields in the Tests table?

[17/09/2016 10:46:49] narbeshuber: You would need to have 10 fields: rating0, rating1,... and interpretation0, interpretation1, etc

[17/09/2016 10:47:26] narbeshuber: Or am I missing some good reason why you or Sander choose to do it with a separate table?

[17/09/2016 10:49:43] Anna Bass: hmm

[17/09/2016 10:49:54] Anna Bass: Sander did it

[17/09/2016 10:50:16] Anna Bass: I think he just followed the separation principle

[17/09/2016 10:50:28] Anna Bass: to ensure the maximum granularity of the tables

[17/09/2016 10:50:44] narbeshuber: yeah, maybe he knows best...

[17/09/2016 10:51:27] narbeshuber: But it just seems to complicate things

[17/09/2016 10:51:48] narbeshuber: and produce more data

[17/09/2016 10:51:58] narbeshuber: and code

[17/09/2016 10:53:43] Anna Bass: I agree with you. It does seem a bit complicated

[17/09/2016 10:53:54] Anna Bass: I'll ask him why he did it like this when he's online

[17/09/2016 10:54:08] narbeshuber: ok

[17/09/2016 10:54:37] narbeshuber: unfortunately, i have to go in few minutes, but I'll be back this evening

[17/09/2016 10:54:53] Anna Bass: oh

[17/09/2016 10:55:09] Anna Bass: okay, just a quick question before you go

[17/09/2016 10:55:16] narbeshuber: sure

[17/09/2016 10:55:18] Anna Bass: what technologies will we need to use during development?

[17/09/2016 10:55:20] Anna Bass: .NET?

[17/09/2016 10:55:24] narbeshuber: yes

[17/09/2016 10:55:31] Anna Bass: okay, thank you

[17/09/2016 10:58:19] narbeshuber: in fact, I'm not sure how you would write a modern Windows app without .NET. Do you?

[17/09/2016 10:58:41] narbeshuber: I mean, have you done it before some other way?

[17/09/2016 11:02:19 | Muudetud - 12:04:38] Anna Bass: no we haven't, but after some googling I found other alternatives that I haven't heard about earlier

[17/09/2016 11:02:55] Anna Bass: but maybe .NET is the only solution, I haven't really digged into these other alternatives

[17/09/2016 11:03:48] narbeshuber: neither have I. I've just always used .NET

[17/09/2016 11:04:45] narbeshuber: and c#, rather than visual basic

[17/09/2016 11:12:25] narbeshuber: by the way, this is going to be a "Windows Store" app

[17/09/2016 11:13:03] narbeshuber: you'll need to answer that question when starting a new application in Visual Studio

#2

[17/09/2016 20:14:39] Anna Bass: hey, what are the Windows versions that our application has to support?

[17/09/2016 20:18:08] narbeshuber: I'm not 100% sure, but I think a Windows Store app has some minimum Windows version - maybe Windows 8? Otherwise, I think we would only need to go back as far as Windows 7.

[17/09/2016 20:19:11] narbeshuber: But from what I remember, a Windows Store app is quite different than a Windows 7 app.... but as I said, I'm not sure.

[17/09/2016 20:24:04] Anna Bass: funny thing is, I'm using Visual Studio 2015 and the lowest version it allows me to choose is Windows 10

[17/09/2016 20:30:58] narbeshuber: Hmmm, interesting... well, I guess that's the new minimum that Microsoft wants to set for Store apps

[17/09/2016 20:34:43] Anna Bass: so what should we do?

[17/09/2016 20:35:54] Anna Bass: by the way, as far as I understood there are no Windows Store templates in VS2015, it's now called Universal

[17/09/2016 20:36:01] Anna Bass: but maybe I'm wrong

[17/09/2016 20:38:33] narbeshuber: I'm sure you're not wrong

[17/09/2016 20:38:55] narbeshuber: but let me check Microsoft documentation on this

[17/09/2016 20:43:10] narbeshuber: "Universal" apps are supposed to run on Phones as well as PCs, which explains the Windows 10 minimum

[17/09/2016 20:43:37] narbeshuber: But I don't know if need to be "Universal" to be accepted into the Store.

[17/09/2016 20:43:59] narbeshuber: Anyway, let's just target Windows 7 as the minimum.

[17/09/2016 20:44:26] narbeshuber: I guess you'll be choosing a Windows Forms app then?

[17/09/2016 20:46:06] Anna Bass: probably, yes. it doesn't ask you to choose minimum versions when creating a Windows Forms app

[17/09/2016 20:46:52] narbeshuber: I don't have strong feelings about this. What would you like to do?

[17/09/2016 20:50:01] Anna Bass: I think I'm gonna google a bit more how to target windows 7 through universal app

[17/09/2016 20:50:29] Anna Bass: because this windows forms thing... I think it's not even MVC

[17/09/2016 20:51:34] narbeshuber: no, Windows forms doesn't enforce any methodology

# 3

[17/09/2016 13:46:09] sander sats: Anna told me you want to remove the rating_labels table nad just add 10 extra columns the tests table for the rating labels (max 5 ratings, name and interpretation fields for each) and I don't agree. 
First: it would make the queries weird... I suppose you would store the field number in the ratings table or something? And then you'd concat to get the field? Seems strange. 
Second: it would put us into a box - sure, there are maximum 5 ratings right now, but what if you want to add a 6th rating? With the current model it would just work, you wouldn't need to change anything. With the fields it would require changin the database.

[17/09/2016 19:53:09] narbeshuber: ok, that's fine