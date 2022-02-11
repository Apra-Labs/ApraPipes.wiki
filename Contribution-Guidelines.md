# Coding style and naming conventions
## Code style and Checks before raising PRs
### Module Properties
* No hardcoding
* Dynamic support to change properties


### Style
* Core logic should be in Detail class
* No declarations in .h file - only base class methods overriding is allowed
* Use mCamelCase
* Format the code using ctrl+shift+I
* No unused variables, unused header files
* No Commented Codes
* If any Detail class variable has to be accessed in module, don't use set, get - make the variables public

### Performance
* No memcopy unless it is unavoidable
* Initialize everything in init
* Destroy everything in term
* Use object pool for temporary variables

### Unit Tests
* Test for each supported color format
* If output is image - use saveorcompare
* Always use FileReader as input for transform modules
* Use step rather than pipeline.run_all_threaded()
* Test for dynamic change of props and validation
* Use external sink module wherever applicable
* Unit test should not have sleep

## Naming conventions

**Name modules classes as follows**

[Name][Src/Xform/Sink]{_OptionalPlatform} 

e.g.
* AudioRecordSrc
* AffineXform_NPPI
* etc.

A platform variant should be created in very rare scenario. As far as possible we should try to 
1. Consolidate all platform variants into a single module
1. Offer a common interface
1. Learn the users intentions via input/output pins or have explicit option about which variant to use.

**Name modules properties as follows**

Module properties should be named exactly like this: \<ModuleName\>Props. This will be used in automation very soon

 
# Step to Contribute to apraPipes :- External Contributers
* Make your own [fork](https://docs.github.com/en/github/collaborating-with-pull-requests/working-with-forks/about-forks)
* Create a new branch for every feature/module
* Fetch from [main](https://github.com/Apra-Labs/ApraPipes/) repo and merge to new branch
* Push new branch to your fork
* Make new [pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) (PR) from the branch

# Step to Contribute to apraPipes :- Apra Labs Contributers
* Contact code owners to be added as a collaborator
* Pick up an issue / create an issue and assign it to your self
* Create a branch from [main](https://github.com/Apra-Labs/ApraPipes/) repo and push your changes in the branch
* Create pull request from the new branch and assign a reviewer.
* Update branch from main whenever needed
* After all checks pass feel free to merge your changes to main
