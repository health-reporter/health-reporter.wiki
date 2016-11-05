[12:57:43] Anna Bass: hello!

[12:58:06 | Muudetud - 13:01:08] Anna Bass: I have made two mockups for the new appraisal view, could you check them out?

[12:58:49] Anna Bass: this would be the first view that asks for a name of the appraiser and the date

[12:59:24] Anna Bass: just like you wanted, this view goes before the view where the measurements are inserted

[12:59:41 | Muudetud - 13:01:37] Anna Bass: then, by clicking the "Next" button the user is taken to this next view

[13:00:17 | Muudetud - 13:00:45] Anna Bass: here you can drag and drop the tests and the presets to the right part of the screen

[13:03:02 | Muudetud - 13:03:25] Anna Bass: now, if a test is a measurement, then the three input fields for the trials will be shown. if it is a formula, then somehow the input fields for the formula will be shown, but I couldn't really make it look pretty so I just left it out for now

[13:06:06] Anna Bass: and since you didn't want a view to manage presets in, I've put it right here to the new appraisal view. so you can rename it (pencil icon) and delete it (trash bin icon)

[13:42:11] narbeshuber: The first screen is fine, but the second is not the right approach.

[13:42:39] narbeshuber: Test selection and data entry (entering test scores) are two separate activities.

[13:43:04] narbeshuber: Data entry should be done directly on the appraisal history grid.

[13:44:16] narbeshuber: Also, to simplify things, forget about trials. Just have the user enter one number.

[13:45:32] Anna Bass: okay so you only want the user to be able to choose tests/presets in this view?

[13:45:45] narbeshuber: yes

[13:45:59] Anna Bass: and then when they press "ok", the user is taken to the appraisal history view, and then they can add the measurements

[13:46:08] narbeshuber: yes

[13:46:25] Anna Bass: but what if the user wants to remove or add some tests to the current appraisal?

[13:46:51] Anna Bass: then somewhere in the bottom of the appraisal history view must be corresponding buttons for that

[13:46:56] narbeshuber: highlight the row and press delete

[13:47:44] narbeshuber: or right-click to show a pop-up menu, which show delete

[13:48:28] Anna Bass: what is the point of this selecting tests/presets screen then? if everything can be added/removed right there in the appraisal history view

[13:49:20] narbeshuber: how do you add tests to the history view with a tests/presets screen?

[13:49:52] narbeshuber: withOUT

[13:51:22] Anna Bass: somewhere in the bottom might be a button for that

[13:51:42] Anna Bass: or a dropdown, or whatever

[13:52:10] Anna Bass: how else will the users add new tests to the current appraisal, after the appraisal has already been created?

[13:53:54] narbeshuber: that's right, there must be a button for adding tests to the current appraisal...

[13:54:12] narbeshuber: you will see this button in my mockup

[13:54:59] Anna Bass: oh yeah, you're right

[13:55:05 | Muudetud - 13:55:28] Anna Bass: I forgot about that button

[13:56:48] Anna Bass: so choosing tests screen is not needed then? or actually, it might be convenient to add the tests/presets in bulk rather than clicking on that "Add Test" button all the time

[13:57:06] narbeshuber: correct!

[13:57:29] Anna Bass: okay, got it

[13:57:52] narbeshuber: Show the whole list of tests (with categories) and let the use "checkmark" the tests that should be in the appraisal.

[13:58:43] narbeshuber: the USER

[14:04:21] Anna Bass: should we show the tests that are in a preset when the user is choosing them for an appraisal?

[14:06:12] narbeshuber: Just let the user choose a preset in this "Test Selection" screen

[14:06:33] narbeshuber: A preset just saves the user of manually checking 30 or 40 tests

[14:07:01] Anna Bass: so we're assuming that a user has memorized what tests they had put there

[14:07:13] narbeshuber: yes

[14:07:42] narbeshuber: and if they forgot, they will be reminded after the they make a preset choice.

[14:07:50] narbeshuber: no harm done

[14:12:34] Anna Bass: will this do?

[14:14:26] narbeshuber: you would never select two presets for one appraisal

[14:15:31] Anna Bass: why though?

[14:16:17] narbeshuber: Just because we have defined a preset as "All the test that belong a particular appraisal."

[14:17:46] Anna Bass: but we can still select tests in addition to a preset right?

[14:17:53] narbeshuber: yes

[14:18:04] narbeshuber: or remove

[14:18:20] Anna Bass: a radio button it is then

[14:21:28] narbeshuber: with a choice for "No Preset Tests", of course

[14:21:54] Anna Bass: well you can unselect the radio buttons as well

[14:22:10] narbeshuber: Really?

[14:22:22] Anna Bass: some of them, yeah :D

[14:22:31] narbeshuber: I didn't know that.

[14:22:43] narbeshuber: (I'm not sure the user would no that either :)

[14:22:53] narbeshuber: know

[14:24:11 | Muudetud - 14:24:20] Anna Bass: okay, in that case it's better to make checkboxes that would make all other choices unavailable if a user picks one

[14:25:00] narbeshuber: You are redefining the meaning of a checkbox control

[14:25:22] narbeshuber: This against software development law :)

[14:25:34] narbeshuber: I would just use a list

[14:27:22] Anna Bass: with a list, renaming and deleting presets would be a headache

[14:28:18] Anna Bass: or not

[14:28:30] Anna Bass: we can show the buttons after the user chooses a preset

[14:28:40] narbeshuber: No need to rename. Deleting can just be select and press delete button.

[14:29:29] narbeshuber: Or yes, as you say, show the "Delete Preset" button when a preset is selected.

[14:29:41] narbeshuber: You will also need an "Add Preset" button

[14:31:10] Anna Bass: alright

[14:33:15] narbeshuber: ok

[14:33:53] Anna Bass: yess!

[14:33:54] Anna Bass: thanks

[14:34:12] narbeshuber: no problem

[16:02:15] Anna Bass: there's two more things I need to get straight

[16:02:45] Anna Bass: so when the user is on the Appraisal History view and presses that "New Test" button, the new screen is not shown right? adding new tests is done right in this screen

[16:28:55] narbeshuber: I imagined only one way to add tests - through the screen you showed above. Clicking "New Test" just opens this screen, and if the current appraisal has tests already, then the tests for this appraisal are already checked.

[16:29:28] narbeshuber: This is just what I had imagined. I'm not sure if this approach is ideal.

[16:30:06] Anna Bass: oh, okay

[16:30:30] Anna Bass: and presets can also be added through this screen right?

[16:30:50] narbeshuber: right

[16:31:16] Anna Bass: okay good

[16:31:30] Anna Bass: now what about that "Add new preset" button (the plus sign) under the list of presets?

[16:31:44] Anna Bass: it should open a new screen where tests can be chosen

[16:32:37] narbeshuber: In my mind, adding a new preset just saves a records of the tests that are currently checked.

[16:32:54] narbeshuber: You wouldn't need another screen.

[16:34:16] Anna Bass: aaah, well it isn't intuitive at all then

[16:34:31] Anna Bass: I mean the place this button is in

[16:34:39] Anna Bass: we should place it into the Choose Tests column

[16:34:54] narbeshuber: ok

[16:36:55] Anna Bass: wait wait wait

[16:37:10] Anna Bass: isn't it the same button that we have right now on the Appraisal History view?

[16:37:30] Anna Bass: this "Add these tests to preset" button

[16:38:24] narbeshuber: I don't see a "Add these tests to preset" button

[16:38:50] Anna Bass: well the plus sign and a bolded text, Add these tests to preset

[16:38:54 | Muudetud - 16:39:10] Anna Bass: right above the Triceps Skinfold test

[16:39:17] narbeshuber: Oh, I guess you put that there?

[16:39:25] Anna Bass: yes, we did

[16:39:42 | Muudetud - 16:39:59] Anna Bass: it serves the same purpose as that + button on the selectring tests screen

[16:40:31] narbeshuber: I think it should probably go on the "Selecting Tests" screen

[16:40:56] narbeshuber: Creating Presets is not a common activity

[16:41:03] Anna Bass: okay, if you say so

[16:41:45] narbeshuber: I think so...

[16:43:04] Anna Bass: let it be in the Selecting Tests screen, we wouldn't need another screen then

[16:43:19] narbeshuber: right

[16:43:25] Anna Bass: otherwise we would need to show a new window, asking to give a name for this preset

[16:43:37] narbeshuber: agreed

[16:46:01] Anna Bass: something like this then

[16:46:55] narbeshuber: yes, something like that

[16:49:03] Anna Bass: okay, sorted