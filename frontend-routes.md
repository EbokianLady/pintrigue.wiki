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
* * BoardNewForm (onClick)
* * PinNewForm (onClick)
* `/users/:userId/pins`
* * ProfileComponent
* * PinIndex
* * * PinIndexItem
* * BoardNewForm (onClick)
* * PinNewForm (onClick)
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
* `/users/:userId/edit`
* * EditUserForm
* `/boards/:boardId`
* * BoardShow
* * * PinIndexItem
* * BoardEditForm (onClick)
* * PinNewForm (onClick)
* `/pins/:pinId`
* * PinShow
* * PinEditForm (onClick)




