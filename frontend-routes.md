# Frontend Routes

## Component Tree
* Root
* * App
* * * NavBar
* * * Main Component

## The following routes, defined in app, render in the Main Component
* `/`
* * Discovery Feed
* `/login`
* * SessionForm
* `/signup`
* * NewUserForm
* `/users/:userId` or `/users/:userId/boards`
* * ProfileComponent
* * BoardIndex
* * * BoardIndexItem
* `/users/:userId/pins`
* * ProfileComponent
* * PinIndex
* * * PinIndexItem
* `/users/:userId/followers`
* * FollowsHeaderComponent
* * FollowersComponent
* * * FollowersIndexItem
* `/users/:userId/following/` or `/users/:userId/following/users`
* * FollowsHeaderComponent
* * FollowingUserComponent
* * * FollowingUserIndexItem
* `/users/:userId/following/boards`
* * FollowsHeaderComponent
* * FollowingBoardComponent
* * * FollowingBoardIndexItem
* `/boards/:boardId`
* * BoardShow
* * PinIndex
* * * PinIndexItem
* `/pins/:pinId`
* * PinShow




