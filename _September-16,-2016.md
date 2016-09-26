# 1

[16/09/2016 21:09:17] Anna Bass: Good evening!

[16/09/2016 21:09:22] Anna Bass: we've fixed the database model

[16/09/2016 21:09:41] narbeshuber: great, thank you

[16/09/2016 21:12:28] Anna Bass: please have a look when you have time and tell me what you think

[16/09/2016 21:12:52] narbeshuber: I'm reviewing it now

[16/09/2016 21:14:58] narbeshuber: The first thing I noticed is that you're missing Updated and Updated fields for many of the tables.

[16/09/2016 21:15:53] narbeshuber: Also, there is no need for min and max for age, normF and normM fields

[16/09/2016 21:17:43] narbeshuber: appraisal_tests is missing "Trials" field(s)

[16/09/2016 21:21:16] narbeshuber: ID fields are marked as INT, but they are actually UUIDs, a character type

[16/09/2016 21:23:26] narbeshuber: someone will have to explain the test_categories "parent_id" field to me... I have a bad feeling that this implies some sort of infinite hierarchy

[16/09/2016 21:27:42] Anna Bass: okay, added the missing fields and changed INT to UUID

[16/09/2016 21:27:53] Anna Bass: now as for the age and norms

[16/09/2016 21:28:04] Anna Bass: both age and norms are ranges that have minimums and maximums

[16/09/2016 21:28:21] Anna Bass: so how else are we going to store these ranges?

[16/09/2016 21:28:55] narbeshuber: the max for one record is the min for the next record

[16/09/2016 21:29:11] narbeshuber: you would repeating data needlessly

[16/09/2016 21:29:26] Anna Bass: aah right

[16/09/2016 21:30:47] narbeshuber: the final record (within an age record) would have no associated rating - it would just indicate the maximum allowable value for the test

[16/09/2016 21:31:17] narbeshuber: otherwise, you're data structure will work I think, but...

[16/09/2016 21:32:24] narbeshuber: I'm now looking at 11 tables, where I used to see 4 :)

[16/09/2016 21:32:51] narbeshuber: But if you all feel this best, that's ok with me

[16/09/2016 21:34:57] narbeshuber: One more thing, which I said to Rain, I don't think SQLite requires that you specify text length -VARCHAR(45)

[16/09/2016 21:35:22] narbeshuber: In any event, 45 character are too few for many of the fields

[16/09/2016 21:35:56] narbeshuber: test name and test description, for example

[16/09/2016 21:36:22] narbeshuber: and formulas, of course

[16/09/2016 21:36:41] narbeshuber: and interpretations

[16/09/2016 21:38:01] Anna Bass: yeah, it's just that the program we're using to draw these models puts 45 by default. In SQLLite there even is no VARCHAR as far as I'm concerned, it's TEXT or something

[16/09/2016 21:38:20] narbeshuber: oh, I see. ok

[16/09/2016 21:38:56] Anna Bass: also

[16/09/2016 21:38:57] Anna Bass: http://stackoverflow.com/questions/17277735/using-uuids-in-sqlite

[16/09/2016 21:39:12] Anna Bass: I think we're gonna go with BLOBs

[16/09/2016 21:39:51] narbeshuber: hmmm, I'll have to read that. I didn't know it was any big deal.

[16/09/2016 21:41:03] narbeshuber: I hope using a BLOB type does hurt performance. Can you even index a BLOB field?

[16/09/2016 21:42:39] narbeshuber: stack overflow seems to think you can... so, good

[16/09/2016 21:43:45] Anna Bass: one more thing

[16/09/2016 21:43:48] Anna Bass: about the Trials

[16/09/2016 21:44:05] narbeshuber: yes?

[16/09/2016 21:44:32] Anna Bass: won't it be better if we computed the average in the frontend, so that only one number would go to the database?

[16/09/2016 21:44:38] Anna Bass: or keeping them all is necessary?

[16/09/2016 21:44:54] narbeshuber: I used to think the same thing...

[16/09/2016 21:45:22] narbeshuber: until my customers called up and asked: "What happened to my trial measurements???"

[16/09/2016 21:45:30] Anna Bass: :D

[16/09/2016 21:45:34] Anna Bass: lol

[16/09/2016 21:45:35] Anna Bass: okay

[16/09/2016 21:45:50] narbeshuber: I agee though.

[16/09/2016 21:46:10] narbeshuber: It's not that it's hard to store the trials, but

[16/09/2016 21:46:57] narbeshuber: it's not easy to make the trials visible to the user, while still keeping the interface clean.

[16/09/2016 21:47:30] narbeshuber: I'll be interested to see what you come up with. :)

[16/09/2016 21:50:45] Anna Bass: returning to the min/max topic

[16/09/2016 21:50:46] Anna Bass: you said

[16/09/2016 21:50:47] Anna Bass: the max for one record is the min for the next record

[16/09/2016 21:50:58] Anna Bass: but what about the min for the first record and max for the last?

[16/09/2016 21:51:26] Anna Bass: maybe we could store these maxs and mins in the test table?

[16/09/2016 21:51:48] narbeshuber: the min for the first record IS the min for the test (within the age)

[16/09/2016 21:52:35] narbeshuber: There is no need to have a min for age. That's determine by the date of birth.

[16/09/2016 21:53:21] narbeshuber: As I wrote above, you will need an extra record to store the max, within an age range, and this record would have a null rating

[16/09/2016 21:53:57] narbeshuber: To me, that's preferable to adding fields to the tests table

[16/09/2016 21:57:13] narbeshuber: I can think of a function that given age, score, gender, could query the ratings table and return the correct rating, or indicate that the score is either too low or too high.

[16/09/2016 21:57:59] narbeshuber: I'm sure you can too! :)

[16/09/2016 22:51:50] Anna Bass: I have some questions about the third mockup in the pdf

[16/09/2016 22:51:54] Anna Bass: the client's view I mean

[16/09/2016 22:52:13 | Muudetud - 23:54:31] Anna Bass: there is a 'Clients' button on the left, what does it do exactly?

[16/09/2016 22:52:36] Anna Bass: does it download all the clients or something? because the icon on it represents downloading usually

[16/09/2016 22:58:53] narbeshuber: oh, that's just a button to get back to the list of clients

[16/09/2016 22:59:18] narbeshuber: perhaps it's not a good choice of symbol

[16/09/2016 22:59:46] Anna Bass: oh, I see

[16/09/2016 22:59:50] narbeshuber: I was kind of borrowing from the mobile app world..

[16/09/2016 23:00:15] narbeshuber: In Windows, screen tend to just pop up, and then close with an X

[16/09/2016 23:00:41] narbeshuber: but I imagined something smoother, like sliding up and down.

[16/09/2016 23:00:55] narbeshuber: But, really, it's your choice.

[16/09/2016 23:01:05] Anna Bass: okay

[16/09/2016 23:01:33] Anna Bass: what about the 'Reports' button? report making is out of scope for our project, but does the button have to do anything? is it at all necessary?

[16/09/2016 23:02:40] narbeshuber: For this project, it does nothing. Eventually, it will need to build a report (for the client) from the data on screen.

[16/09/2016 23:03:43] narbeshuber: I put it there so that you would know that a button is needed eventually, and that your design should reflect this

[16/09/2016 23:04:09] Anna Bass: okay

[16/09/2016 23:04:18] Anna Bass: so do we leave this button clickable, but it will just be unresponsive?

[16/09/2016 23:06:21] narbeshuber: that's fine with me, but perhaps your instructor will want a message of some kind, I don't know.

[16/09/2016 23:07:40] Anna Bass: yeah, I'll need to ask him that

[16/09/2016 23:07:51] Anna Bass: next question

[16/09/2016 23:08:01] Anna Bass: under the name, there's 'University of Tartu' there

[16/09/2016 23:08:20] Anna Bass: does it correspond to the groupName field in the database?

[16/09/2016 23:08:25] narbeshuber: yes

[16/09/2016 23:08:52] Anna Bass: but it is not a required field

[16/09/2016 23:09:14 | Muudetud - 17/09/2016 00:10:53] Anna Bass: if it is left blank, then nothing will be shown under the name. is it ok?

[16/09/2016 23:10:24] narbeshuber: Currently, when there is no group name, the client's name becomes centered vertically.

[16/09/2016 23:10:53] narbeshuber: It's more work, but it looks much better.

[16/09/2016 23:11:37] narbeshuber: However, I'm not sure how the Android team plans to handle groupName. They may want to make it a required field.

[16/09/2016 23:12:15] narbeshuber: I'm not sure about this.

[16/09/2016 23:13:55] Anna Bass: hmm I was actually thinking that instead of having a group name under the name, it would be better to put the client's sex there. because for some nationalities, you can't really tell whether we're dealing with a male or female, some of the names are really confusing :D and there is actually no way to understand it unless you click 'Update' and see the sex there

[16/09/2016 23:14:51] narbeshuber: Well, that's true...

[16/09/2016 23:16:16] narbeshuber: but I'm not sure that gender warrants a whole line

[16/09/2016 23:16:45] narbeshuber: for what is (usually) not an issue

[16/09/2016 23:16:52] Anna Bass: maybe just an F or an M

[16/09/2016 23:17:12] narbeshuber: yes, I think so

[16/09/2016 23:18:20] Anna Bass: so are we putting F/M instead of the group name?

[16/09/2016 23:18:45] Anna Bass: still, a little letter taking up the whole line...

[16/09/2016 23:18:51] narbeshuber: you mean when the group name is blank?

[16/09/2016 23:19:03] Anna Bass: yeah

[16/09/2016 23:19:06] narbeshuber: no, that would look awful

[16/09/2016 23:19:14] narbeshuber: no balance

[16/09/2016 23:19:39] Anna Bass: maybe put a person's name on its own row, and then all additional information on the row below it

[16/09/2016 23:19:47] narbeshuber: I was thinking you wanted to add m/f somewhere else, and have it always displayed.

[16/09/2016 23:20:53] narbeshuber: All the additional information?

[16/09/2016 23:21:09] Anna Bass: ah I meant age, sex and the group name

[16/09/2016 23:21:16] Anna Bass: so it would look like this

[16/09/2016 23:21:26] Anna Bass: Robert Smith
M, 28, University of Tartu

[16/09/2016 23:22:06] narbeshuber: But again, you may only have M, 28 on a single line

[16/09/2016 23:23:03] narbeshuber: In that case, I would write out Male, 28 years old

[16/09/2016 23:23:38] narbeshuber: But I'm still not convinced this is ideal

[16/09/2016 23:24:20] Anna Bass: okay seems like we can't avoid this vertical alignment thing :D

[16/09/2016 23:24:48] narbeshuber: Vertical alignment isn't SO bad :D

[16/09/2016 23:25:56] narbeshuber: Perhaps you could put 28 on the far right of the oval and M on the far left... if you wanted to show gender always.

[16/09/2016 23:26:01] narbeshuber: Just a thought.

[16/09/2016 23:26:37] Anna Bass: but is the group name that important though?

[16/09/2016 23:27:04] narbeshuber: To be honest, I don't know.

[16/09/2016 23:28:26] narbeshuber: But I've always thought that if I can show group name in a clean, attractive way, I should.

[16/09/2016 23:29:00] Anna Bass: okay

[16/09/2016 23:33:20] Anna Bass: what about the tests that are not numerical? how will they look like in the client's view?

[16/09/2016 23:33:54] narbeshuber: That's a good question. I don't know.

[16/09/2016 23:35:28] narbeshuber: Currently, I just display non-numeric test info the "Note" field. But I'm not all sure that's the best approach.

[16/09/2016 23:36:35] narbeshuber: This is actually one of the trickier UI challenges

[16/09/2016 23:37:50] narbeshuber: My mockup doesn't really answer this question.

[16/09/2016 23:39:16] Anna Bass: alright, we'll need to figure something out then

[16/09/2016 23:39:46] narbeshuber: yes, I don't think you can put the exact solution in a document

[16/09/2016 23:40:56] narbeshuber: you just have to know that, somehow, the user must be able to add observations to an assessment

[16/09/2016 23:42:49] narbeshuber: and these observation can be several words, or even whole paragraphs

[16/09/2016 23:43:38] narbeshuber: But you probably don't need to show the whole paragraph all the time... just hint at it, then let the user click to see more...

[16/09/2016 23:43:42] narbeshuber: again, just a though.

[16/09/2016 23:44:54] narbeshuber: In general, it's important the users be able to enter both numbers and text quickly, moving as easily as possible from one test to the next.

[16/09/2016 23:45:29] narbeshuber: You don't want them to have to open and close windows just to add different types of information.

[16/09/2016 23:45:54] narbeshuber: Most health assessment software is horrendous in this regard.

[16/09/2016 23:51:28] Anna Bass: what tool did you use to make the mockups?

[16/09/2016 23:52:04] narbeshuber: Adobe Illustrator

[16/09/2016 23:52:59] Anna Bass: for Sum of Five Skinfolds and two other tests, it shows a coloured dot next to the name of the test

[16/09/2016 23:53:07] Anna Bass: but for Waist Girth for example, it doesn't

[16/09/2016 23:53:13] Anna Bass: why so?

[16/09/2016 23:53:55] narbeshuber: For every rating number (0, 1, 2, 3, 4) there is a corresponding color. That's the dot.

[16/09/2016 23:54:18] narbeshuber: But some/most tests do not have ratings.

[16/09/2016 23:54:46] Anna Bass: aah, I see now

[16/09/2016 23:55:15] narbeshuber: There are many ways you could show the user the rating

[16/09/2016 23:55:38] narbeshuber: Currently, I show the rating word, like "Excellent".

[16/09/2016 23:55:58] narbeshuber: But I think just color is enough, and perhaps better.

[16/09/2016 23:57:19] Anna Bass: ok

# 2

[16/09/2016 22:05:54] sander sats: hey, you said we don't need to age min/max for the ratings

[16/09/2016 22:05:58] sander sats: but I think we do

[16/09/2016 22:06:10] sander sats: because you have many norms for one age bracket

[16/09/2016 22:06:23] sander sats: you have 20-30 good, 20-30 bad, 20-30 very good

[16/09/2016 22:06:42] sander sats: each of those has different norms

[16/09/2016 22:06:46] sander sats: am I missing something?

[16/09/2016 22:09:09] narbeshuber: I think we both might be missing something...

[16/09/2016 22:10:23] narbeshuber: Why don't I send you an example of what I mean in any email tomorrow... with some sample data.

[16/09/2016 22:13:00 | Muudetud - 23:15:33] sander sats: I'd prefer to get this wrapped up tonight, but if you don't have time tonight then send it to me as soon as possible

[16/09/2016 22:13:25] narbeshuber: ok, let me see if I can explain

[16/09/2016 22:14:33] narbeshuber: lets take the case where the test has only one age range.

[16/09/2016 22:14:54] narbeshuber: In the age column, you would have just 0

[16/09/2016 22:15:27] narbeshuber: you would one record for each of the possible ratings.

[16/09/2016 22:15:38] sander sats: then I would put nulls for both min and max in my model, yeah

[16/09/2016 22:16:02] sander sats: for age, and can sitll have different norms for different ratings

[16/09/2016 22:16:16] narbeshuber: well, min would always be the norm with the lowest score

[16/09/2016 22:17:02 | Muudetud - 23:18:44] sander sats: okay, total min and max would be min and max of all the ratings, that makes sense

[16/09/2016 22:17:46] narbeshuber: let's say the test has norms like 20 40 60 80

[16/09/2016 22:17:58] narbeshuber: with min of 0 and max of 100

[16/09/2016 22:18:20] narbeshuber: then you would need six records

[16/09/2016 22:18:43] narbeshuber: first record: age 0, norm 0, rating 0

[16/09/2016 22:19:02] narbeshuber: second record: age 0, norm 20, rating 1

[16/09/2016 22:19:21] narbeshuber: third record, age 0, norm 40, rating 2

[16/09/2016 22:19:44] narbeshuber: fourth record, age o, norm 60, rating 3

[16/09/2016 22:19:52] narbeshuber: fourth record, age o, norm 80, rating 5

[16/09/2016 22:20:09] narbeshuber: sixth record, age o, norm 100, rating NULL

[16/09/2016 22:20:26] narbeshuber: sorry, that should have been rating 4, not 5

[16/09/2016 22:21:30] narbeshuber: then, if your test has another age range, you would have another 6 records.

[16/09/2016 22:21:40] sander sats: yeah

[16/09/2016 22:22:09] sander sats: for some reason I thought some norms could possibly have overlap in their ranges but that's not possible

[16/09/2016 22:22:19] narbeshuber: right

[16/09/2016 22:22:35] narbeshuber: ranges are always continguous

[16/09/2016 22:23:47] sander sats: so the age is the minimum age from which the rating applies

[16/09/2016 22:23:57] narbeshuber: yes

[16/09/2016 22:24:49] narbeshuber: the ratings table does not need to check for valid ages

[16/09/2016 22:25:30] sander sats: but let's say you have only one norm for each age

[16/09/2016 22:26:21] narbeshuber: you mean a test that is either healthy or healthy?

[16/09/2016 22:26:31] sander sats: then you would go: age 0, norm null, rating 1

[16/09/2016 22:26:40] sander sats: age 20, norm null, rating 1

[16/09/2016 22:26:42] sander sats: etc?

[16/09/2016 22:27:16] sander sats: or norm 0?

[16/09/2016 22:27:23] narbeshuber: A test can't have fewer than 2 records per age range

[16/09/2016 22:27:46] narbeshuber: Otherwise there would be no need for rating ranges at all

[16/09/2016 22:28:49] narbeshuber: The first record for the age are would have a certain norm, which separates, for example, health scores from unhealthy scores.

[16/09/2016 22:29:46] narbeshuber: the second/last record with the age range would have the norm equal to the maximum allowable value for the test (within the age range) and NULL for rating.

[16/09/2016 22:31:53] narbeshuber: Sorry, I wrote that a test can't have fewer than 2 records within an age range - I might 2 rating ranges.

[16/09/2016 22:32:06] narbeshuber: There would always be at least 3 records.

[16/09/2016 22:32:10] narbeshuber: for example.

[16/09/2016 22:32:21] narbeshuber: age 8, norm 0, rating 0

[16/09/2016 22:32:58] narbeshuber: age 0, norm something, rating 2

[16/09/2016 22:33:25] narbeshuber: age 0, norm maximum, rating NULL

[16/09/2016 22:33:59] narbeshuber: For a test with NO ratings, I think you would still have 2 records...

[16/09/2016 22:34:13] narbeshuber: age 0, norm minimum, rating NULL

[16/09/2016 22:34:34] narbeshuber: age 0, norm maximum, rating NULL

[16/09/2016 22:34:57] narbeshuber: of maybe in this case you could leave age null as well

[16/09/2016 22:35:46] sander sats: yeah... but this is why I was thinking, that maybe we should put the min and max in the tests table. Then we wouldn't have these NULL ratings

[16/09/2016 22:36:18] narbeshuber: true, but is that preferable?

[16/09/2016 22:36:19] sander sats: so when you have a test with no ratings, it wouldn't have any ratings in the DB either

[16/09/2016 22:36:28] sander sats: I don't know which would be better

[16/09/2016 22:37:14] narbeshuber: To be honest, currently I DO have min/max in the tests table.

[16/09/2016 22:37:34] narbeshuber: But it never seemed optimal to me.

[16/09/2016 22:39:16] narbeshuber: For one thing, you would be defining a min/max for ALL age ranges. This is not THAT bad, but not ideal.

[16/09/2016 22:39:56] sander sats: you were thinking it should have different min/max for different age ranges?

[16/09/2016 22:40:18] sander sats: then the NULL option would definitely be better

[16/09/2016 22:41:00] narbeshuber: Well, it's been one min/max per test for years, and no one has complained, but... I don't know.

[16/09/2016 22:42:18] sander sats: let's stick with the nulls, then. I doubt it'll be a huge deal either way

[16/09/2016 22:42:28] narbeshuber: agreed

[16/09/2016 22:42:28] sander sats: I updated the model