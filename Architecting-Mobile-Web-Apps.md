# Architecting Mobile Web Apps (Google I/O 2019) - Michael Bleigh

- https://www.youtube.com/watch?v=NwY6jkohseg&list=PLOU2XLYxmsILVTiOlMJdo7RQS55jYhsMi&index=60&t=0s

- Firebase Hosting
- Firebase Auth
- Cloud Firestore

```
00:00 [MUSIC PLAYING]
00:04 MICHAEL BLEIGH: Good morning, everyone.
00:06 And welcome to Architecting Mobile Web Apps with Firebase.
00:10 [APPLAUSE]
00:13 Thank you.
00:14 That's exciting.
00:15 This is very early for that kind of applause,
00:17 so I appreciate it.
00:19 My name is Michael Bleigh.
00:20 I'm an engineer on the Firebase team.
00:22 And before we dive in, first, I would
00:24 like you to think of a number between 1 and 10.
00:31 All right?
00:32 Picture it in your mind.
00:34 Now, multiply that number by 2.
00:38 You've got a new number.
00:40 Multiply that new number by 5.
00:46 Now divide that by your original number and now subtract 7.
00:56 Through my magical, mentalist powers,
00:59 I can tell you that the number you are now thinking of is 3.
01:08 So now I either just blew your mind,
01:10 or you have some basic idea of how arithmetic works.
01:14 Either way, what I actually did is something else.
01:17 I distracted you for about 45 seconds.
01:20 And in that time, you could have downloaded 2 megabytes
01:24 over a 2G connection.
01:27 So that's about the size of the average website.
01:31 Yikes.
01:32 Because in the real world, we don't
01:34 get 45 seconds of distracting patter
01:37 when users are loading our websites.
01:39 Instead, we get a tiny loading bar at the top of our browser
01:43 and a glaring white expanse of blankness.
01:47 So for my next trick, it'll be a little bit different.
01:51 I'm going to make a web application appear.
01:54 It'll be great.
01:55 Let's switch over to the demo.
01:59 So here you can see I have a blank white screen.
02:02 I'm on about:blank.
02:03 This is the web equivalent of nothing up my sleeve.
02:08 And we're going to visit my web app, which
02:10 is called TaskMagician.
```

## TaskMagician

- https://taskmagician.firebaseapp.com/

```
02:13 And, oh, I should note that I have my network throttled
02:16 to 3G, so this is at least a simulated mobile environment
02:19 here.
02:20 So you can see, it loaded pretty quick.
02:22 I've got a nice little landing page.
02:23 Oh, I've got a little checklist application.
02:26 That seems neat.
02:27 Let's go ahead and try signing in.
02:30 That pops up and asked me to choose a Google account using
02:34 Firebase Auth.
02:37 So I sign in with my Google account.
02:39 And it drops me into my main application.
02:42 And I have a few different task lists here,
02:44 but the one that seems kind of relevant
02:45 is speak at Google I/O.
02:48 So let's see what's on the list.
02:49 We've got perform goofy icebreaker magic.
02:52 Done.
02:53 We have sign into demo app.
02:55 Also done.
02:56 Check off this task.
02:58 Done.
03:01 Now the-- oh, go offline.
03:05 That's rough.
03:06 This a live demo.
03:07 Going offline is never fun in that kind of environment.
03:10 But you know what?
03:11 It's Google I/O. I'm feeling good.
03:12 Let's do it anyway.
03:13 So we're going to go offline.
03:16 And to give ourselves a little extra challenge,
03:18 let's go offline and edit this task.
03:23 So far so good.
03:24 My application is still working even though my network
03:26 is completely disconnected.
03:28 You can see because I've made sure
03:29 that my app tells you in big letters that you're offline.
03:33 I'm also going to say, yeah, I've gone offline,
03:35 and I've edited this task.
03:37 But, of course, this isn't that tough
03:40 because I've gone offline, but I'm still
03:42 on my initial page load.
03:43 The really rough thing is what happens
03:45 if I try to refresh right now.
03:47 Oh, scary.
03:48 So I'm going to go ahead and do that.
03:50 And look at that.
03:52 Everything came back.
03:54 Actually, almost everything came back.
03:56 My user profile image did not load,
03:59 which shows you that this is a live demo
04:01 and not me completely fooling you.
04:04 So not sure why that happened.
04:06 But there's a little bit more here
04:09 than meets the eye as well because I
04:10 have open in another window the same application
04:15 opened on a different account that
04:16 is sharing the same speak at Google I/O task list.
04:20 So you can see that this task has
04:22 been checked off because I did it while I was still online.
04:25 This one is still the same as I left it before I went offline.
04:29 So, well, OK, I've shown that the online version hasn't
04:32 been updated.
04:34 But really to bring this magic trick home,
04:36 we're going to need to bring this back online
04:38 and hope that we see what we're hoping to see.
04:42 So now I've brought this back online.
04:45 And in the background, there's a little bit
04:47 of magic happening because the Cloud Firestore
04:49 SDK is reconnecting to the network
04:53 and syncing the changes that I made offline back online.
04:57 And so you can see that the changes that I
04:59 made in my offline tab have now synchronized with the changes
05:02 that I made in my online tab and both are working together.
05:07 Whoo, yeah, magic.
05:10 Let's go back to the slides.
05:11 [APPLAUSE]
```

## Great web apps are magical

```
05:15 So great web applications are magical.
05:19 A great web app feels fast.
05:21 It loads almost instantly.
05:23 Every tap elicits an instantaneous reaction.
05:26 You never have to worry about whether switching off
05:28 of Wi-Fi as you leave the house is
05:30 going to make everything slow and janky or completely broken.
05:34 But the reality is web apps aren't
05:36 magic in the supernatural sense.
05:38 There's no wizards or prophecies or dragons.
05:41 No.
05:42 Web applications are magic in the close up magic sense.
05:46 They're card tricks.
05:47 They're the kind of magic that makes
05:48 you think you're seeing one thing,
05:50 and then you're seeing something else.
05:53 Great web apps aren't real magic,
05:55 but they are carefully crafted illusions.
05:59 Now, you may not think of them this way,
06:02 but web apps are actually all about sleight of hand.
06:05 As web developers, it's our job to trick the user into thinking
06:09 they're seeing a full-fledged application well
06:11 before we've actually had time to fetch, parse, and load
06:15 all of the different pieces of our web app.
06:18 So how do we do it?
```

## How do we craft a convincing illusion?

```
06:20 How do we build an illusion so convincing
06:23 that it becomes indistinguishable
06:25 from the real thing?
06:27 Well, it's time to reveal web developments biggest secrets.
06:31 And, of course, like any good magician,
06:33 I'm going to need an assistant.
06:35 Oh sorry, not this assistant, although it is very helpful.
06:39 This one.
```

## Firebase

```
06:40 Firebase provides tools and cloud services
06:43 that can help you craft your illusion
06:46 and even pull off some feats that are really difficult
06:48 otherwise.
06:49 We've already seen this in action from our demo earlier.
06:54 And we had four assistants from Firebase in that demo.
```

## Firebase Hosting

- Automatic zero-configuration HTTPS
- Global CDN
- NEW! Free \*.web.app domain name.

```
06:57 We had Firebase Hosting, which provides
07:00 automatic, zero configuration, HTTPS web hosting for your app.
07:04 It also serves content over a global CDM
07:06 so that you know it's fast.
07:08 And newly launching at Google I/O this year,
07:11 every Firebase Hosting website gets a free web.app subdomain.
07:15 So now you can go figure out the cleverest name you can think
07:18 of to claim your .web.app.
```

## Firebase Auth

- Identity as a service
- Password, Phone Linked Providers

```
07:21 Next, we have Firebase Auth, which you also saw,
07:24 which provides identity as a service.
07:26 It gives you a variety of mechanisms
07:28 from email and password to phone number
07:30 to authenticated linked accounts like Google
07:33 that you saw in the demo.
```

## Cloud Firestore

- Realtime synchronization
- Works offline
- Latency compensation

```
07:36 We also have Cloud Firestore, which
07:38 provides a real-time synchronization
07:42 to a cloud database from clients across the world.
07:46 This works, not only online, but offline as well, as you saw.
07:51 And
07:52 I want to explain a concept that might
07:54 be a little confusing at first.
07:55 It's something called latency compensation.
07:58 Now, in reality, the offline scenario is the worst case,
08:02 but it's not the most common case.
08:04 Lots of times, you're using an application,
08:07 and it's not that your network is totally gone, it's just bad.
08:10 You're going through a tunnel, or you're
08:12 in an area that just doesn't have very good data coverage.
08:15 And, in that case, the data is slow,
08:17 but it's still going online.
08:19 And the Cloud Firestore SDK implements
08:22 something called latency compensation, which
08:24 is that when you make changes, it
08:26 applies them locally before it waits for the server
08:29 to acknowledge the change.
08:31 So if I write to a document in Cloud Firestore,
08:33 it will immediately reflect that in my UI
08:36 and then send it off to the server assuming
08:38 that everything's good.
08:39 Now, if the server rejects that, the Firestore SDK
08:42 is smart enough to say, oh, that change was rejected,
08:45 so I'm going to revert back to the previous version.
08:47 But most of the time, it succeeds.
08:49 And so most of the time, your users experience
08:52 instantaneous reactions to their writes
08:55 without having to wait for the server.
08:59 And finally, you didn't really see it in action.
```

## Cloud Functions

- Event-driven trusted code
- Scheduled execution

```
09:01 But behind the scenes, Cloud Functions is also working here.
09:04 Cloud Functions allows you to run server-side trusted code
09:08 without having to run the server yourself.
09:11 And there are two ways that it was working in this demo.
09:13 The first is there's a scheduled execution.
09:15 So this little app has the concept of scheduled task lists
09:19 that recur every day.
09:20 We recently launched the ability to schedule functions
09:23 on a Cron-like basis.
09:24 And this will automatically create new lists every day
09:27 or on a time period that I've programmed.
09:29 In addition, Cloud Firestore can be
09:31 great for data normalization.
09:33 So, in this case, whenever I complete or uncomplete a task,
09:37 there's a Cloud Function that will
09:38 update my list with the number of complete tasks
09:41 from that list.
09:42 That allows me to have a really quick view
09:44 of the number of tasks that were complete without having
09:47 to manually sync that from the client every single time.
09:51 So these are the ways that Firebase was assisting us.
09:54 But again, we're here to talk about magic.
09:57 And when you're building a web application,
10:00 it's actually not that different from performing a magic trick.
10:04 And Penn and Teller have something
10:06 that they call the seven principles of magic.
10:08 And these are essentially seven moves
10:10 that magicians will do that pile up
10:13 together to create most of the illusions
10:15 that you'll see from magicians.
10:17 I'm going to go through them now.
```

## 7 principles of magic

- Misdirection
  - To lead attention away from a secret move.
- Palm
  - To hold an object in an apparently empty hand.
- Ditch
  - To secretly dispose of an unneeded object.
- Steal
  - To secretly obtain a needed object.
- Load
  - To secretly move a hidden object to where it is needed.
- Simulation
  - To give the impression that something that hasn't happened, has.
- Switch
  - To secretly exchange one object for another.

```
10:19 The first is one that you're probably all
10:20 familiar with-- misdirection.
10:22 That's to lead attention away from a secret move.
10:24 That's, hey, look over here when something's happening over
10:27 here.
10:29 Next is palm, to hold an object in an apparently empty hand.
10:32 You've probably seen that with card tricks
10:34 when there's a card hidden behind the magician's hand.
10:37 Ditch-- to secretly dispose of an unneeded object,
10:40 like, oh, here, let me see that coin.
10:42 It's over my shoulder.
10:43 It's gone, disappeared, yay magic.
10:46 Steal-- to secretly obtain a needed object.
10:49 So that's I pull something from my pocket when
10:51 it doesn't look like I'm doing that
10:52 so that I have it for later.
10:54 And load is related to move that hidden object
10:56 to where you need it.
10:59 Simulation-- to give the impression that something that
11:02 hasn't happened has.
11:04 So that's I throw an object, but I actually keep it in my hand.
11:07 Your eye travels with the motion of my throw,
11:10 but actually, it's still in my hand.
11:12 And finally, switch-- to secretly exchange
11:15 one object for another.
11:17 So I've done a lot of talking about magic,
11:19 and I better actually pay this off by tying it back
11:21 to web development.
11:22 So let's make some magic and talk
11:25 through the steps of my demo but this time in the context
11:30 of the seven principles of magic and the actual code
11:33 that I wrote.
```

## Misdirection

- Display a static landing page with all critical styles inlined.
- Show loading indicator for non-functional UI.

```
11:34 We start with some misdirection.
11:37 We display a static landing page with all critical styles
11:40 inlined.
11:41 We show a loading indicator for non-functional UI.
11:45 Now the first time that a user visits your page
11:47 is pretty much the most critical moment in their experience
11:51 because that's going to decide whether they
11:53 wait for it to load or whether they abandon it completely.
11:57 And the best way to make sure that they stick around at least
11:59 long enough to find out what your app is about
12:01 is if you don't need anything fancy
12:04 to get to that first paint.
12:06 And so what I like to do is use completely static content
12:09 that's just right in the HTML.
12:11 There's no JavaScript.
12:12 There's no server requests.
12:14 There's no SDKs or libraries or frameworks.
12:17 It's just good old HTML and CSS.
12:20 So this is the rough structure of my demo app
12:24 simplified a little bit.
```

```html
<!DOCTYPE html>
<html>
  <head>
    <script defer type="module" src="/module/main.js" />
    <script defer nomodule src="/nomodule/main.js" />
    <link rel="preload" href="/app.css" as="style" />
    <link rel="preload" href="/module/chunk-abc123.js" as="script" />
    <title>TaskMagician</title>
    <style>
      /* critical first-load styles */
    </style>
  </head>
  <body>
    <section id="lander"></section>
    <section id="loader"></section>
    <link rel="stylesheet" href="/app.css" />
    <section id="app"></section>
  </body>
</html>
```

```
12:26 And you can see that I have three main HTML sections--
12:30 one called lander, one called loader, and one called app.
12:34 So the lander is where I put all of my static content
12:37 for the landing page.
12:39 The loader is just a full page spinner.
12:41 And app is where I actually use JavaScript
12:43 to render my application once everything is ready.
12:48 But for the first load, these are the only parts
12:51 that actually matter.
12:53 I have a style tag in the head of my HTML
12:56 that contains all the styles to display that static landing
12:58 page.
12:59 Now sometimes, your landing page is actually
13:02 pretty complex and figuring out what
13:04 the critical style to inline is can be difficult.
13:06 So I'm not saying that this is just,
13:08 oh, just cram the entire thing in the head,
13:10 and you'll be fine.
13:11 There is some nuance here.
13:13 But the idea is that you have as few network round
13:16 trips as possible to get something
13:18 displayed on the page.
13:20 Next, we perform a steal.
```

## Steal

- Fetch slim JS "control" bundle immediately.
- Preload full JS, app CSS.

```
13:23 We fetch a slim JavaScript control bundle immediately
13:26 when the page loads, and we preload our full application
13:31 JavaScript and CSS.
13:33 So how does this work?
13:35 Well, here in my head, you can see
13:37 that I have essentially four things that I'm pre-loading.
13:41 First, I have a script-type module that points
13:44 to a module/main.js.
13:47 Next, I have a script nomodule pointing to nomodule/main.js.
13:52 If you aren't aware of this pattern,
13:53 this is actually a really important one
13:55 to learn because it's developing quickly
13:57 into a great way to minimize your JavaScript bundle size.
14:01 Script type module is only recognized by browsers
14:05 that support ES modules.
14:06 So they can import modules using the ES module syntax.
14:10 But importantly, the only browsers
14:12 that understand ES modules also understand
14:15 a whole lot of other things, probably async
14:17 await, probably all kinds of things
14:19 that you might be loading polyfills
14:21 for in your application normally.
14:24 So if you use script type module,
14:26 you can omit all of those polyfills
14:28 that you were using that don't apply to browsers that support
14:31 modules.
14:32 Now, you might be thinking, OK, that's great,
14:34 but I need broader browser support than that.
14:36 I can't just support browsers that have modules.
14:39 And that's why the browser technology
14:41 has a really clever hack of this nomodule.
14:44 So script nomodule will be completely ignored
14:48 by browsers that understand ES modules.
14:51 But browsers that were created before that
14:53 don't recognize this at all, so they just
14:55 load it like normal JavaScript.
14:57 So this sort of works like the various hacks that you
15:00 used to use to do differential CSS loading or other kinds
15:03 of techniques where the new browser understands
15:06 the new thing, the old browser understands the old thing,
15:09 and so you have the ability to sort of fork the path that you
15:12 go on and really save in byte size on your JavaScript
15:17 bundles.
15:18 Now most JavaScript bundlers have some way
15:21 to compile multiple targets.
15:23 And so if you can configure your bundle
15:25 to point to both a module version and a no
15:28 module version, then you're going to save some bytes.
15:31 Next, we have a few preload links.
15:33 Link rel preload tells the browser,
15:36 I'm going to need this very soon,
15:38 so go ahead and start fetching it,
15:40 but don't actually do anything with it yet.
15:42 And we do that here with our application CSS
15:46 and with some additional JavaScript
15:47 that we're going to need that is loaded by the main JavaScript
15:50 bundle.
15:51 So that's the way that we are stealing
15:54 all of the secret items that we're going to need later
15:56 to make our application work.
15:59 Next, we do a switch.
16:01 Oh, sorry, one more tip on this.
16:04 There is actually a style sheet link
16:06 right in the middle of the page, which
16:07 you may not have seen a bunch.
16:10 This is a nifty thing that I just learned about recently.
16:13 Modern browsers will work by rendering the entire page up
16:16 to that point then blocking and loading the CSS
16:18 before it renders additional elements.
16:20 That's really useful to us here because that
16:22 means our entire landing page content
16:24 can be loaded before we ever even try
16:27 to load the application CSS.
16:29 Older browsers won't necessarily do that.
16:31 They might block on the entire render,
16:34 but it still will end up with the same effect.
16:36 It'll just take a little bit longer.
16:38 So this is sort of safe to do and works better
16:40 for modern browsers.
16:42 Next, we perform a switch.
```

## Switch

- Attach interactivity, remove loading indicator from static page elements.

```text
16:44 We attach interactivity, remove the loading indicator,
16:49 and we removed the loading indicator from the static HTML
16:51 over landing page.
16:53 So this is just a really simple JavaScript.
```

```js
const el = document.getElementById('sign-in-button');

el.removeAttribute('disabled');
el.textContent = 'Sign in with Google';

el.addEventListener('click', async () => {
  document.body.classList.add('loading');
  const { auth } = await import('./firebase-auth');
  await auth().signInWithPopup(new auth.GoogleAuthProvider());
  document.body.classList.remove('loading');
});
```

```
16:55 We have essentially a sign in button
16:57 that we're going to grab.
16:58 We're going to remove the disabled attribute.
17:00 We're going to change the text from loading
17:02 to sign in with Google.
17:03 And we're going to add a click listener
17:05 to it that will perform our actual sign in action.
17:08 And our sign in action is done using Firebase Auth.
17:12 And it's very simple here.
17:14 We just say auth.signInWithPopup,
17:16 and we provide a Google Auth provider.
17:18 But the important thing to note here
17:20 is that I am using an asynchronous import
17:22 to pull in that module.
17:24 And by doing that, that means that I
17:26 don't have to have the entire Firebase Auth SDK loaded
17:29 in my initial bundle.
17:30 It can be fetched asynchronously when this loads.
17:33 And that is the extra chunk that I was pre-loading in my HTML.
17:39 And so we do this sort of progressive loading.
17:41 And that's sort of the idea here.
17:42 You're trying to keep just ahead of your user.
17:45 You're trying to have just enough of your application
17:47 working so that they don't notice that you're still
17:49 loading other parts.
17:51 Next, we do a simulation.
```

## Simulation

- Full-screen UI transition when user clicks SIgn In.
- User feels like the app is responsive, but actually we're still waiting for the main JS bundle to load.

```
17:53 Now you didn't see this in the demo
17:54 because I talked long enough that it didn't matter.
17:58 But sometimes, you might click that sign in button
18:00 before the Firebase Auth SDK has fully loaded.
18:03 And again, one of the most critical things
18:05 that you need to do when building a web application
18:07 is make sure that it is immediately
18:10 responsive to user interaction.
18:12 So if a user taps a button, the worst thing you can do
18:14 is have nothing happen.
18:16 And so, in this case, rather than have nothing happen,
18:19 if the Firebase Auth SDK hasn't loaded yet,
18:21 we transition to a full page loading screen,
18:24 which at least lets the user know,
18:25 hey, I got your interaction, I'm working on it,
18:28 just give me a second.
18:30 So the way that we do that, in my case, is really simple.
18:33 I just add a loading class to the document body,
18:36 and I remove it when I'm done with my work.
18:38 And then I have some CSS that just displays a full page
18:42 spinner essentially on top of everything else.
18:45 Now, this is a pretty crude method,
18:46 but it's actually really effective.
18:48 And at least when you're starting out,
18:50 this can be a good way to just have, OK,
18:52 I need to just indicate that I'm loading for a minute.
18:54 Let me stick this in there.
18:56 And if you want to do sort of complex page transitions
18:58 and animations and things like that, you can build to that,
19:01 but you can start from here.
19:04 Next, we perform another switch.
```

## Switch

- Main bundle is now loaded and takes over, seamlessly enabling full interaction.
- Firebase Auth pops user out to Google sign-in.

```
19:06 The main bundle is now loaded, and it
19:08 takes over seamlessly enabling full interaction, at least
19:11 for Firebase Auth.
19:13 And so Firebase Auth SDK takes over and pops the user out
19:16 to the Google sign in.
```

```ts
const db = firebase.firestore();
db.collection('lists')
  .where('users', 'array-contains', user.uid)
  .onSnapshot((snap) => {
    setState({ lists: snap.docs.map((doc) => doc.data()) });
  });
```

```
19:19 Now, I want to talk a little bit here
19:22 about sort of the meat of the state machine of your web
19:25 application.
19:26 So we're using Firestore as our main data source
19:29 for our web application.
19:31 And you've probably heard of the idea of a central state store
19:35 where you change the state store and then that causes things
19:38 to render.
19:39 And adding Firebase can work really well in that mix.
19:43 It just goes above everything else.
19:45 So what we're going to do is, first, we're
19:47 going to attach listeners to a Firestore collection,
19:50 in this case.
19:50 But essentially, that can be a collection
19:52 or a document in your database.
19:54 And that listener will get fired every time the document
19:56 changes or the query changes.
19:59 And so we listen to that, and then we
20:01 set our central state store based on the results
20:05 of those queries.
20:06 And so I take the data from Firebase,
20:08 and now I set it in my central store.
20:10 Then, in my central store, I subscribe to changes in that,
20:15 and I trigger rendering.
20:17 So, in this application, I used lit-html
20:19 as my rendering engine.
20:20 But this is really framework agnostic.
20:23 You can do this with pretty much any of the modern frameworks
20:25 because all of them pretty much support
20:27 some kind of central state store that triggers rendering.
20:30 And it's just a pretty good model
20:32 because it's easy to reason about.
20:34 You have state changes.
20:35 State changes trigger rendering.
20:38 Finally, the question is, what happens when the user interacts
20:41 with my application?
```

```ts
// connect UI actions back to Firebase
function createList(title) {
  db.collection('lists').add({
    title,
    users: [user.uid],
    status: 'active',
  });
}
```

```
20:43 And the temptation is, well, OK, that changes the application
20:47 state as well.
20:48 But because of Firebase's real-time aspects
20:51 and because Firestore has that latency compensation I talked
20:54 about, the best thing to do is actually
20:56 have user interactions talk directly to the Firestore SDK.
21:01 And so when the user does an action, like submits a form,
21:04 I just immediately go straight to the Firestore SDK,
21:06 and I say, OK, well, now I'm going to add a new list here.
21:09 And because all of my listeners are real time
21:11 and because latency compensation will apply those changes
21:14 before it waits for the server, that will immediately trigger
21:17 my listener to say, oh, this query
21:19 has changed, and so here's a new document,
21:21 which then pipes into my state, which then flows down to my UI.
21:25 And so you have this nice circle where
21:27 it goes Firebase to state to UI and then back to Firebase.
21:32 And that's sort of the core loop of the application.
21:34 So that's a quick aside.
21:35 I just wanted to talk it through because that's something
21:38 that I think is just a useful mental model for how
21:40 to work with this.
21:42 So now, we're done.
21:43 Right?
```

## Tada!

- Our application is now loaded, the user is signed in, and the full experience is at the user's fingertips.
- But wait...

```
21:44 Our application is loaded.
21:45 The user is signed in.
21:46 The full experience is at the user's fingertips.
21:49 But what happens if our user refreshes the page?
21:53 We spent all of this effort making sure that this landing
21:56 page appears instantaneously as soon as the page is loaded,
22:00 which means that now that the user is signed in,
22:02 when they refresh, isn't that landing page just
22:04 going to show up again and then flash into the application
22:07 when it's loaded?
22:08 That's the worst.
22:09 I hate that.
22:11 And so now we're going to perform a ditch.
22:13 We know the user is signed in, so we
22:15 don't show the landing page.
22:17 And this is something where if you're
22:19 sort of familiar with the different web APIs,
22:21 you might cringe a little because I'm
22:23 going to use local storage to do this, which
22:25 is a synchronous API that lots of people
22:26 hate for very good reasons.
22:28 But it's also really good to do this specific thing, which
22:31 is at the very beginning of my page
22:34 before I've done anything else, I start my static HTML,
22:38 and the body has a class pending on it.
```

```ts
// in index.html, just after <body class="pending">
if (localStorage.getItem("signedin")) {
  document.body.classList.add("signedin");
}
document.body.classList.remove("pending");

// in main app bundle
firebase.auth().onAuthStateChanged(user => {
  if (user) {
    localStorage.setItem("signedin", "true")
  } else {
    localStorage.removeItem("signedin");
  }
});

/* in critical inlined css */
body.pending {
  visibility: hidden;
}
```

```
22:41 And before I've done anything else,
22:43 I check if there is an item in local storage called signed in.
22:46 If it's there, I add a class to the body that says,
22:49 hey, I'm signed in, and then I remove the pending class.
22:52 So it's just a couple lines of JavaScript.
22:54 But what it does is say, before you've done anything else,
22:58 before you've rendered any of the landing page HTML,
23:00 before you've done literally anything,
23:02 check to see if we're signed in.
23:04 And if we are signed in, add a class.
23:07 Now in my main app bundle, I just
23:08 listen to the Firebase Auth state.
23:11 And if there's a user, I set that item.
23:13 If there's not a user, I remove it.
23:15 And then in my critical inline CSS,
23:17 I just make sure that body.pending,
23:19 which is something that only happens for a split second
23:22 when the page first loads, hides the entire page.
23:26 So this is very hacky and very crude but also very effective.
23:30 I don't get a flash of my landing page
23:33 when I'm trying to load my signed in application.
23:35 Again, it's all about sleight of hand.
23:38 So, OK, now, our application is loaded.
23:41 The user is signed in.
23:42 The full experience is at our fingertips.
```

## Tada!

- Our application is now loaded, the user is signed in, and the full experience is at the user's fingertips.
- Take a bow!

```
23:45 But, oh no, the user has lost their internet connection.
23:49 Surely, our illusion is doomed.
23:52 Well, not quite.
23:55 Let's rewind back to the very beginning of our user's journey
23:57 because there was actually a little bit more
23:59 going on than meets the eye.
24:02 We did a palm before anything else was happening.
```

## Palm - 24:06

- A service worker caches our HTML, JS, CSS and images.
- Firestore SDK caches all fetched application data.

```
24:06 We used two technologies to do this--
24:07 Service Workers and the Firestore SDK.
24:11 Now Service Workers are a browser technology
24:13 that allows you to intercept network requests
24:16 and behave differently based on any number of factors,
24:20 including whether the user is offline or not.
24:22 So we use a Service Worker to cache
24:25 all of the static assets, our HTML, JavaScript, CSS,
24:29 and images, and we use the Firestore SDK
24:32 to cache all of our fetched application data.
24:35 And I'm going to take that second one first
24:37 because enabling offline persistence in Firestore
24:40 is like so easy that I'm still amazed by it.
24:43 It's this.
```

```ts
// call before fetching any data
await firebase.firestore().enablePersistence(
    experimentalTabSynchronization: true
);
```

```
24:43 It's literally one call, and now your Firestore app
24:47 will work offline.
24:49 So using the Firestore SDK, you just say enablePersistence.
24:52 In this case, I passed an option that
24:54 makes it work from across multiple tabs as well.
24:57 And you're done.
24:59 That's literally all you have to do.
25:00 And now all of the data that you fetched from Firestore
25:03 will automatically be cached offline in an IndexedDB
25:07 in your browser, so whatever you fetched will be available.
25:11 And you still use the same exact SDK
25:13 calls that you used when you were online to interact
25:16 with this offline data.
25:18 So basically, this one little switch
25:20 can just turn your application into something that's
25:22 capable of working offline.
25:24 That's really impressive.
25:25 And I'm really proud of all of my teammates
25:28 that have made that work.
```

```ts
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/service-worker.js');
  });
}
```

```
25:30 We also need a Service Worker because if you refresh
25:33 the page, it doesn't matter if you
25:34 have all this data in IndexedDB if you
25:36 don't have the HTML and JavaScript that reads the data.
25:39 And so we just look to see if the browser supports a Service
25:43 Worker.
25:44 If it does, we wait until the page is loaded,
25:46 and then we register our Service Worker.
25:48 But, of course, we have to actually create
25:50 the Service Worker that's going to do all the caching.
25:52 And this is, again, why I'm glad I have teammates
25:54 and other teams that do all kinds of cool things
25:56 because we can use Workbox for this.
```

## Workbox

```
25:59 Workbox is a library that's published
26:01 by Google that provides you a number of tools
26:04 for creating and utilizing Service Workers to do
26:07 common tasks.
26:08 In this case, what we want to do is
26:11 cache all of our static assets so
26:13 that they can be used offline.
26:17 You can use Workbox as sort of a programmatic JavaScript API
26:20 in your Service Worker for advanced use cases,
26:23 or you can actually use Workbox to generate your Service
26:26 Worker from scratch, which is what I did for this demo.
26:29 So here is my Workbox configuration,
```

```ts
{
  globDirectory: "public",
  swDest: "public/service-worker.js",
  navigateFallback: "/index.html",
  naviagetFallbackBlacklist: [/^\/__/],
  runtimeCaching: [
    {
      urlPattern: /^https:\/\/(fonts\.googleapis\.com|fonts\.gstatic\.com|lh3\googleusercontent\.com)/,
      handler: "staleWhileRevalidate",
      options: {
        cacheName: "google-assets-cache"
      }
    }
  ]
}
```

```
26:32 and it has just a few small parts to it.
26:34 First, we have the directory that we're going to glob.
26:38 So this is essentially, where are all of your static files?
26:41 And it's just going to go through, find
26:43 all your static files, and add them into the cache.
26:46 Next, we say, where do we want to generate the Service Worker?
26:49 So obviously, I put that into the directory
26:51 where my static files are.
26:54 Next, we have the navigationFallback
26:57 and the navigationFallbackBlacklist.
26:59 The navigateFallback is essentially your single page
27:02 application routing solution.
27:05 So you say, whenever we're offline, if you go to a URL
27:09 that I don't recognize, instead just serve index.html.
27:12 So it's the same thing that you've
27:14 used for any kind of single page routing on Firebase Hosting
27:17 or anywhere else as well.
27:19 One other thing that we want to add
27:21 is we actually want to add a blacklist
27:23 to the navigateFallback of any URLs
27:25 that start with slash double underscore because Firebase
27:29 and Firebase Hosting reserve that namespace
27:32 to do some things like interacting with Firebase
27:34 Auth for the redirects out to Google.
27:36 And so you don't actually want your Service Worker
27:38 serving up the index.html because sometimes
27:41 that cache can trample over the user interactions
27:45 that you need with Firebase.
27:47 The last thing that we do is some runtime caching,
27:50 which is where we define a URL pattern and say,
27:53 anything that you load from these URLs,
27:56 I want you to automatically cache.
27:58 And then, I want you to serve the stale version,
28:01 the cached version, even when I'm
28:03 online while you go and fetch a fresh version
28:06 and put it into the cache.
28:08 So we use this for Google Fonts.
28:10 And we also use this for our profile image, which
28:13 is the thing that didn't work in the demo,
28:15 and I'm not entirely sure why.
28:16 But it's definitely worked most of the time.
28:21 Next, we perform a ditch.
```

## Ditch

- Hide interactive elements that aren't able to work offline.
- Let the user know they're in offline mode.

```
28:23 We hide interactive elements that
28:25 aren't able to work offline.
28:27 Now I didn't really demo this as much, but in this application,
28:31 creating a list is a little bit more complicated than just
28:33 interacting with tasks.
28:35 And there's an Add List button on the Home page,
28:38 and that just fades out when you go offline.
28:41 And there's also an Archive List button that
28:43 fades out when you go offline.
28:45 The way that this works-- this is
28:47 like one of my favorite things to do that I just
28:49 put in every application almost right away
28:51 because it's surprisingly easy, and it gives you
28:53 just a lot of flexibility.
```

```ts
function updateOnlineStatus() {
  navigator.online
    ? document.body.classlist.remove('offline')
    : document.body.classlist.add('offline');
  setState({ online: navigator.online });
}

window.addEventListener('online', updateOnlineStatus);
window.addEventListener('offline', updateOnlineStatus);
updateOnlineStatus();
```

```
28:55 You can listen to events on the browser that
28:57 tell you when you're offline.
28:59 And you can also use this navigator.online with horrible
29:02 capitalization-- that's like the worst web standard right
29:05 there--
29:06 to tell whether or not the browser is currently online.
29:10 And so the first thing I do is I just add
29:12 these event listeners to online and offline,
29:15 and I make sure that I do two things.
29:17 First, I add a class to the body that says, I'm offline.
29:20 Which means using only CSS, I can just
29:22 say, well, if it's body.hidden and it's something with a class
29:28 that's say hidden while offline, then just display none.
29:31 That's the easiest way to just make
29:32 things disappear off of your site when you're offline.
29:35 That's also what triggered the transition
29:37 from the purple background to the gray background
29:39 with the offline banner is just using the CSS of, well,
29:43 the body says offline.
29:45 I also put that into my state so that I can actually
29:47 understand throughout my application
29:49 whether or not I'm offline.
29:53 Next, we perform a simulation.
```

## Simulation

- Service worker intercepts network requests and responds to them.
- Firestore SDK reads data from local persistent cache when network calls fail.

```
29:54 So when you actually refresh the page while you're offline,
29:57 the Service Worker intercepts the network requests
30:00 and responds to them.
30:01 It simulates like you're online.
30:03 So the browser, the actual page itself, it just
30:06 gets the same response as it normally gets.
30:08 And it just chugs merrily along its way.
30:09 Oh, I've got this HTML.
30:11 I've got this JavaScript.
30:12 I've got the CSS.
30:13 I've got all the things I need to make a page.
30:16 And the Firestore SDK simulates you
30:18 being online by reading from the IndexedDB cache
30:21 locally instead of from the network.
30:23 So you have these two helpers in Service Worker and Firestore
30:26 that are assisting you in simulating an online experience
30:30 even when you're offline.
```

## Load

- Firestore automatically syncs when connection is restored, applying local writes and receiving changed data.

```
30:33 Next, what happens when you go back online.
30:35 Firestore automatically syncs when the connection
30:38 is restored applying local rights
30:40 and receiving the changed data.
30:42 And so your offline goes back to your online.
30:46 And that's what we saw when the data synced back up when
30:48 we went online.
30:50 So this gives us the ability to work offline even
30:53 across multiple browsers, come back online,
30:57 and everything will just sync back.
30:58 Now, there is a small caveat in that the last write
31:02 wins with the offline mode.
31:03 So whoever essentially comes back online last,
31:07 their changes are going to get applied
31:08 as if they had just happened.
31:10 And so you need to think about that when structuring your data
31:12 model to make sure you don't have offline trampling
31:15 happening, where somebody works offline
31:18 and then just blows away the changes
31:19 that someone else made online.
31:21 There are a variety of ways to tackle that,
31:23 and it's not the topic here, but it is something to call out.
31:27 So with all of that, we have performed a number of tricks.
31:31 We have continuously tried to fool the user into thinking
31:35 that everything is working, everything
31:37 is perfect and slick and polished and functional,
31:40 even when behind the scenes, we are scrambling
31:42 trying to keep ahead of the user,
31:44 loading JavaScript and changing page state
31:46 and making sure that we're saving everything.
31:48 But, in the end, we did it.
```

## We did it!

```
31:50 We have a fast-loading web application
31:52 that syncs in real time and keeps working even
31:54 when we're offline.
31:56 And that's pretty magical.
31:59 But, of course, this isn't the end of the road
32:01 because magic takes practice.
32:04 Over time, you will hone your craft
32:07 and learn ever more convincing ways
32:09 to trick people into thinking that your web app is awesome.
32:13 And maybe over time with enough iterations,
32:17 it actually will be awesome because an illusion that
32:20 is utterly convincing is indistinguishable
32:23 from the truth.
32:24 So every day, you have an opportunity
32:26 to find a new rough spot in your app, the little slip where
32:30 the audience can see the card up your sleeve,
32:33 and you can polish it.
32:35 But how do you know where to look?
32:38 And that's where one last assistant comes into play.
```

## Firebase Performance Monitoring

- Now available for web!

```
32:42 Here at Google I/O, we've brought Firebase Performance
32:46 Monitoring to the web.
32:48 Firebase Performance Monitoring measures the performance
32:50 of your application in the hands of real users on real devices.
32:56 Here's just a screenshot.
32:57 That's an example of what it looks like.
32:59 It can show you the distribution of how
33:01 real users are experiencing your app in the wild.
33:04 And Firebase Performance Monitoring
33:06 measures many of the most important metrics
33:10 like First Contentful Paint and time
33:12 to interactive automatically just by dropping in the SDK.
33:17 It can tell you exactly the way that your audience
33:20 is experiencing your illusion of a web application.
33:23 And critically, it can show you how
33:26 an illusion that's utterly convincing to someone
33:29 on the latest pixel phone on a 4G network
33:32 might not work so well for someone on an older
33:35 device and a slower network.
33:37 You can break this data down by connection type or device type.
33:41 And you can see, oh wow, my first page load
33:43 is horrible on this specific type of phone.
33:46 And maybe my JavaScript is consuming too much CPU,
33:49 or maybe I'm just loading too many things,
33:52 and the network connectivity here is really bad,
33:54 and it can't do parallel requests.
33:57 Firebase Performance Monitoring is completely free.
34:00 And it gives you the access to real user monitoring,
34:03 which is really important if you want to craft
34:06 that convincing illusion.
```

## Helpful resources

- firebase.google.com
- web.dev

```
34:08 So what I hope I've done today is spark some ideas
34:14 as to how you can make better web applications by focusing
34:17 on how your application appears and feels to users
34:21 because ultimately, it doesn't matter
34:23 how messy your application is under the covers.
34:25 What matters is the real experience of your users
34:29 when they visit the application.
34:31 And so by using these tricks and other ones that you'll invent
34:34 and other ones that other people will invent
34:36 and stringing them all together, you
34:38 can craft this convincing illusion of an amazing web
34:41 application.
34:43 Thanks for your time.
34:44 And if you'd like to chat more, I'll
34:45 be heading over to the Firebase Sandbox area right now.
34:48 Enjoy the rest of Google I/O.
34:50 [MUSIC PLAYING]
```

## References

- https://www.youtube.com/watch?v=NwY6jkohseg&list=PLOU2XLYxmsILVTiOlMJdo7RQS55jYhsMi&index=60&t=0s
- https://web.dev/
