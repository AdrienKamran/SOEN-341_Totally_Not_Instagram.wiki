## **January 17, 2020**


   Our first meeting was after the tutorial with duration of half an our. During the scrum, we get to know each other and 
 also discussed each team members previous experience regarding web based application.
   For our communication purpose of the Totally_Not_Instagram project, we decided to use slack.
 Therefore Adrien Kamran set up a slack account Totally Not Instagram at slack and invited each member.
   For the technology to used in the project, we had discussion between php, asp, and python Django framework.
 However we decided to use python Django frame work because we think, with python Django framework, it will be 
 easy to handle project like Totally Not Instagram. 

***

## **January 24, 2020**

Our second meeting took place after our scheduled TA meeting, the same day. The following topics were covered:
* Confirmation of additional features: "like" system, image pinning system.
* Sharing of Django and SQLite tutorials with the team.
* Inclusion of an extra "testing" branch, as well as implementation of TRAVIS CI.
* Inclusion of stories and sub-user stories on GitHub.
* Approved future meeting times/dates, for consistency.

***

## **January 29, 2020**

=> Initial layout of web pages confirmed, includes:-

1) Login
  * A form containing a text input for username and password
  * A Sign Up button (at the bottom)

2) Sign Up
  * A form containing a text input for username, password and confirm password (with a responsive conflict checker
    in case username is taken)
  * A Sign Up button (at the bottom)
  * On sign up, shows success/fail response, then redirects to login on success

3) Home feed
  * Static navigation bar (follows the page) at the top of the page contains:
  * The Home button (at the far left)
  * The Settings button (first element on the right)
  * The notifications (like/follow) button (second element on the right), displayed chronologically as a drop-down
  * The Your Profile button (last element on the right)
  * The Time Line scroll on the left half of the page
  * The Your Friends tab (Static)

![84024184_563256564401331_1441866739410272256_n](https://user-images.githubusercontent.com/50927558/73581756-5dd0d780-4458-11ea-9454-7b3705e20ce9.png)

4) Your Profile
  * Profile URL : https://www.instagram.com/yourUsername/
  * Static navigation bar at the top of the page
  * Profile Picture (left of the page)
  * Display Username
  * Edit profile button
  * Number of posts | Follows | Followings
  * Bio Section
  * Pinned Image
  * Post (3 columns)

![83659841_162207861875047_5089403496910815232_n](https://user-images.githubusercontent.com/50927558/73581717-2feb9300-4458-11ea-8dd8-11c9342f8917.png)

5) One post
  * Static navigation bar at the top of the page
  * Image posted
  * Display the username of the user that posted the picture below the picture, on the left half
  * Display the number of likes below the picture, on the right half
  * Display caption below the user’s Username and the numbers of likes
  * Display Comments sections below the caption
  * The Username of the user that commented has bold writing
  * Line separate each comments

![84333681_596169681237275_4801455725312212992_n](https://user-images.githubusercontent.com/50927558/73581773-66291280-4458-11ea-8a94-7cf66315ca83.png)

=> Followers/following numbers should be clickable which then leads to pop up or web page which shows the lists

=> Shared some useful Django tutorials 

***

## **January 31, 2020**

**ATTENDEES:** 

Muhammad, Qandeel, Sarah, Kevin, Adrien

**SUMMARY OF EVENTS:**

* Due to late registration issues, Kevin will no longer be contributing to the project.
* Our TA covered our progress by going over our GitHub repository. We clarified how our issues were being assigned and handled by using a point system. As issues are closed, progress towards each sprint milestone is recorded.
* The Django project/application back-end will be initialized by Muhammad, then pushed to pre-master when it is ready. This will allow everyone else to fetch the project structure and work simultaneously on the requested features, starting with user creation and authentication (login, register, logout).
* User stories will be given more depth with the addition of sub-user stories. This is to fulfill the TA's request.

***

## **February 5, 2020**

**ATTENDEES:** 

Muhammad, Qandeel, Sarah, Adrien

**SUMMARY OF EVENTS:**

* We covered this week's progress. In particular, the project structure has been solidified; the landing page now has its dedicated app directory in Django.
* The next step will be to integrate the login and registration HTML files as Django apps. In parallel, the back-end for user registration will be handled through SQLite. These will both be accomplished (ideally) by the weekend of the 8th of February.

***

## **February 7, 2020**

**ATTENDEES:** 

Muhammad, Adrien

**SUMMARY OF EVENTS:**

* Significant progress has been made with the login and registration features, as well as the comment feature. Database integration for user creation and deletion will be added to reflect the Django-side changes. Front-end styles for the registration page will have to be integrated, ASAP.
* The goal for next Friday will be to have the image uploading system entirely done. The commenting system should be roughly 80% done by then as well. The profile system (individual profile pages per user, gallery system) will be started after Sprint #2 is complete.
* As for division of labor, the individual issues will be split per team member once Sprint #3 begins. That being said, to avoid file conflicts on GitHub, all branches will have to pull from master starting from this weekend.

***

## **February 12, 2020**

### ATTENDEES:

Muhammad, Qandeel, Sarah

### SUMMARY OF EVENTS:
* We covered this week's progress.  In particular, the picture posting feature has been completed with some minor modifications left to be made. Database features have been discussed.
* The next step is to make modifications to the home page and fix some template loading issues which were being faced. Also a description of the project needs to be added in the About page and linked to the home page.

***

## **February 14, 2020**

### ATTENDEES:

Muhammad, Qandeel, Sarah, Adrien

### SUMMARY OF EVENTS:
* The template loading issues have been fixed, and the login page has now been completed. As such, the home page is now complete, with the exception of the implementation of some back-end features (likes and commenting). The front-end components are all present.
* As the deadline for Sprint #3 approaches, our next step will be to complete the front and back-end implementation of each user's personal page, or "gallery". This will be accomplished by creating the front-end template first, then dividing the components to be implemented through tasks/issues.

***

## **February 21, 2020**

### ATTENDEES:

Muhammad, Qandeel, Sarah, Adrien

### SUMMARY OF EVENTS:
* Sprint 3 will require us to have all three core features working and testable using Travis CI. Since Sprint 3 will take place two weeks from now, our goal will be to finish approximately half of our work by next Friday (28th of February).
* The front-end template for the user profile page will be done in parallel with the back-end database linking users to posts, as well as users to comments. The "like" system's front-end will be implemented in parallel, as well. All of the above goals should be reached by next Friday.
* The priority will be the user profile page and the comment feature.

***

## **March 4, 2020**

### ATTENDEES:

Muhammad, Qandeel, Sarah, Adrien (ONLINE MEETING)

### SUMMARY OF EVENTS:
* Efforts were made to recover lost progress due to a bug during back-end development. As it stands, the work necessary for Sprint 3 will still be complete beforehand, albeit with less buffer time than expected.
* The front-end for the user gallery / profile page is now complete. In order to have the images display in a way that account for identical width but unpredictable height, a Bootstrap 4 module called [Masonry](https://mdbootstrap.com/docs/jquery/layout/bootstrap-masonry/) has been implemented. This also reduces the back-end complexity, since all the images can be generated as column elements in one loop.
* The MTV architecture diagram is now complete, and has been added to the repository for viewing. A version has also been included in the Wiki as its own page. MTV architecture differs only slightly from MVC architecture, since Django's controller comes in the form of a URL dispatcher/router and plays a smaller role than the Django templates themselves.
* As for our point system for our issues, we correlate points to effective work days - one point per day, on average. This system is used interchangeably with the work days count in other issues.