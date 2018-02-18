## Current Status
 ![](https://github.com/olin-fse/goober./blob/documentation/images/goos1.png)
 ![](https://github.com/olin-fse/goober./blob/documentation/images/goos2.png)
 ![](https://github.com/olin-fse/goober./blob/documentation/images/goos3.png)
 ![](https://github.com/olin-fse/goober./blob/documentation/images/goos4.png)

## Things I've added this week
 - Frontend
   * Add React-Router settings (took me a while to get it structured)
      - Found [here](https://github.com/olin-fse/goober./tree/seungin/test_setup/frontend/src/js). Is this the right way to set this up?
   * Implement React components including Goo, Goos, GooForm
   * Setup notification toasts using react-toastify
   * Began using react-materialize for styling
 - Backend
   * Add routes for API, fixed things for react-router settings
   * Add DELETE /Goo/:gooid


## Links to Tests
 - Frontend
   * I haven't written any tests yet, looking into snapshot testing suggested [here](https://facebook.github.io/jest/docs/en/tutorial-react.html)
 - Backend
   * I haven't added anything new from the previous check-in. But [here](https://github.com/olin-fse/goober./tree/seungin/test_setup/__tests__)  is the link to my tests.
      
## Issues & Blockers
 - Date Objects: How to store date and time info and handle it effectively?
 - I get too focused on feature developing and have not been writing new tests.
 - I need to implement auth & users. Should I use Auth0? Will this make my life easier?
 - How do you unmount/destroy a React component from DOM when deleting it from db?
 - Working alone really does feel like Full Stack Engineering, but it is definitely taking some time

## MVP Progress (40%, roughly)
 - [x] Can Create pick-up games
 - [x] Display all pick-up games as cards
 - [ ] Users & Auth
 - [ ] Users can make individual profiles
 - [ ] Users can join pick-up games created by others