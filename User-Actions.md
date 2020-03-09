# - [ ] Signing up

- with a Google account
- A dialog window pops up after clicking sign-in buttons
  - Sign-in buttons are loading state while the dialog window shows up
  - Call to action is "Sign up to do bla bla bla" ?
- Seamlessly move to the signed-in state

# Signing in

- Exactly the same way with [signing up](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#signing-up)
- Users don't need to care if it's signing up or in

# Signing out

- by clicking a button
- Seamlessly move to the signed-out state

# Seeing a list of recent posts

- The items are sorted by the date of submission in descending order
- Any user
  - Can see 10 items of the list (no pagination)
    - Title
    - The hero's hand
    - The date of submission
    - Total pot size
  - Can [pick one to see detail](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#seeing-a-post)
- Signed-in users
  - Can [create a new post](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#creating-a-new-post)
- Signed-out users
  - Can [sign up](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#signing-up) or [in](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#signing-in) to create a new post

# Seeing a list of popular posts

- The items are sorted by total number of likes on answers and comments
- Any user
  - Can see 10 items of the list (no pagination)
    - Title
    - The hero's hand
    - The hero's position
    - Total pot size
    - Which street the game ended (preflop, flop, turn, river or showdown)
    - Number of answers and comments
    - Number of likes
    - The date of the last answer, comment or post's submission ("last update")
- Signed-in users
  - Can go to [seeing a post](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#seeing-a-post)
  - Can [create a new post](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#creating-a-new-post)
- Signed-out users
  - Can do
    - Go to [Seeing a post](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#seeing-a-post)
    - Can [sign up](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#signing-up) or [in](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#signing-in) to create a new post

# Seeing a post

- Any user
  - Can see
    - The post title
    - The post body
    - The game situation for the post
    - Who posted it
    - When it was posted
    - [Answers](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#seeing-answers)
- Signed-in users
  - If the user isn't who posted
    - Can [create new answers](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#creating-new-answers-to-posts)
- Signed-out users
  - Can [sign up](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#signing-up) or [in](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#signing-up) to [create new answers](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#creating-new-answers-to-posts)

# Creating a new post

- Only allowed for signed-in users
- Can fill out
  - Title
  - What to ask
  - The game situation
    - Number of players
    - Small blind size (in BB)
    - Big blind size
    - Anti size (in BB) (Optional)
    - If it was a cash game or tournament
    - Which position the hero was
    - The hero's hand
    - Players' actions
      - at Preflop
      - at Flop
      - at Turn
      - at River
      - The player who did
      - Action type (check/call, bet/raise, fold)
      - Bet size (in BB)
    - Community cards at flop (Optional if the game finished up at preflop)
    - Community cards at turn (Optional if the game finished up before turn)
    - Community cards at river (Optional if the game finished up before river)
- Can submit by clicking a button
  - All fields need to be validated
    - Cannot click the button if there's anything invalid
  - Going to loading state until finishing submission
    - [Going to the post itself](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#seeing-a-post) then
- Can cancel by clicking a button
  - Going back to [seeing a list of posts](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#seeing-a-list-of-posts)

# Seeing an answer

- Any user
  - Can see
    - The answer
    - Who answered it
    - When it was answered
- Signed-in users
  - Can [create a new comment to an answer](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#creating-a-new-comment-to-an-answer)
  - Can [put a like or dislike to an answer](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#putting-a-like-or-dislike-to-an-answer)
  - Can [remove a like or dislike from it](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#removing-a-like-or-dislike-from-an-answer)

# Creating a new answer to a post

- Signed-in users
  - Can see
    - Inputted text-based body
    - The user itself (it's gonna be who posts the comment)
  - Can submit by clicking a button
    - All fields need to be validated
    - Cannot click the button if there's anything invalid
    - Going to loading state until finishing submission
    - [Going to the post itself](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#seeing-a-post) then
  - Can cancel by clicking a button
    - Going back to [seeing a list of posts](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions#seeing-a-list-of-posts)

# Seeing a comment

- Any user
  - can see
    - The text-based body
    - Who posted it
    - When it's posted
    - Number of likes
    - Number of dislikes
- Signed-in user
  - Can [create a new comment to the answer](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#creating-a-new-comment-to-an-answer)
  - Can [put a like or dislike to it](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#putting-a-like-or-dislike-to-a-comment)
  - Can [remove a like or dislike from it](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#removing-a-like-or-dislike-from-a-comment)

# Creating a new comment to an answer

- Only allowed for signed-in users
  - Users can see
    - Inputted text-based body
    - The user itself (it's gonna be who posts the comment)
    - Which answer the user is going to create a comment
  - Users can submit by clicking a button
    - The button will be loading state while submission
    - The submitted comment will be seamlessly shown then

# Putting a like or dislike to an answer

- Only allowed for signed-in users
- Allowed as long as the user doesn't have like or dislike on it
  - If the user has liked or disliked, this action is gonna be [removing a like or dislike](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#removing-like-or-dislike-from-answers) instead
- The user can see
  - Which answer it's going to put a like or dislike

# Putting a like or dislike to a comment

- Only allowed for signed-in users
- Allowed as long as the user doesn't have like or dislike on it
  - If the user has liked or disliked, this action is gonna be [removing a like or dislike](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#removing-like-or-dislike-from-comments) instead
- The user can see
  - Which comment it's going to put a like or dislike

# Removing a like or dislike from an answer

- Only allowed for signed-in users
- Allowed as long as the user doesn't have like or dislike on it
  - If the user have liked or disliked, this action is gonna be [putting a like or dislike](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#putting-like-or-dislike-to-answers) instead
- The user can see
  - Which answer it's going to remove a like or dislike

# Removing a like or dislike from a comment

- Only allowed for signed-in users
- Allowed as long as the user doesn't have like or dislike on it
  - If the user has liked or disliked, this action is gonna be [putting a like or dislike](https://github.com/agnosticful/chipstackoverflow-web/wiki/User-Actions/#putting-like-or-dislike-to-comments) instead
- The user can see
  - Which comment it's going to remove a like or dislike

# Changing a user's name

- Only allowed for signed-in users
- Users can see
  - Previous (currently set) name
  - Inputted name (gonna be a new one)
- Submitted by clicking a button
