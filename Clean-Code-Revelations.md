# General
  - Always refactor long stretches of procedural code into functions
  - If reusing another function means returned results are harder to use, write a new function or perform some refactoring
  - Utility/Helper functions should be moved to a separate module/file/etc.. if they are cluttering up the module that they are used in
  - Reflect on adding a new library. Check on what exists already in the project and if it meets your needs.
  - Reflect on using existing routes. Attempt to re-use existing routes as much as possible unless it's very inconvenient or not helpful. At that point you should create a new route.
  - Pros/Cons for Reflection decisions - List why it's good or not good to do something.
# Backend
- Api
  - Responses
    - Should always return an object for a requested resource as this allows for easier maintenance when the shape of the requested data changes or that of the resource.
  - Requests
    - Should always have flat bodies
  - Routes
    - Should accept query params if additional optional data is needed. Don't create extra routes.
    - Should be namespaced according to the resource or concept they are dealing with
    - Should feel free to put routes under a certain namespace in a different the related routing file if the namespace is getting to bloated
    - **ALWAYS** make sure that you alternate params segments with static segments so that you don't accidentally have say double static sesgment match up to a single static and sing param segment route. **THAT WOULD BE BAD**
# Frontend
coming soon