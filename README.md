# swe-sr-1-2

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:
```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = [
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  Patrick: {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Response

Just thinking about it I would definitely go with the array, as it's much easier to iterate through and use `higher order functions` with. Just looking at the object, having each object keys named as something already defined within (`username`) feels redundant (*we aren't running tests we are coding algorithms, redundancy here is unhealthy*).

#### object analysis

While choosing an object is more organized, as it literally puts it in a dictionary format, we lose the ability to easily filter an element by user id and the username value becomes obsolete 

#### array analysis

While choosing an array allows for more iterative and complex fetching of data, we lose a bit of organization and we have to use `higher order functions` or loops to access very specific information rather than being able to use bracket notation.

#### final decision

After deliberation I still landed on choosing an array, when we code it's not so much about prettiness as it is about functionality, and re-usability. An object is pretty and all but for complex data fetches and user sorting the object syntax gets in the way. Arrays work well enough!



