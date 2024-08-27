## Given the following example from the Cypress website:

```
describe('Auth', () => {
  it('user should be able to log in', () => {
    cy.visit('/')

    // open the login modal
    cy.get('button').contains('Login').click()

    // fill in the form
    cy.get('input[type="email"]').type('test@test.com')
    cy.get('input[type="password"]').type('test123')

    // submit the form 
    cy.get('button').contains('Sign in').click()
    cy.contains('button', 'Logout').should('be.visible')
  })
})
```

# Here's how it works internally:

## `'Auth'`
What they have as "Auth" is the name of the feature. For us the same information is the feature file located in `Tests\Web\Features`. In our case is `buy_product.py`. And it will also act as the name of the feature in the reports.

## `it('user should be able to log in'`
The test method inside the feature file. In our case it is called `test_buy_product_from_homepage`

## `cy.visit('/')`
Similar concept with the `url` attribute found inside every `Frontend/Pages`. The difference being that Cypress appends to the base. We load exactly the value. In case of Cypress, the global URL is found in the configuration file. In our case is found inside `dataBroker.py` which is a mixed configuration file.

## `cy.get('button')`
In this example Cypress doesn't use an alias for the sake of simplicity. If I were to do that it would have ended up very messy so I went with a middle ground. Not inside the test, but not a selectors file either. Ours are inside the components. They do support aliases which are variables saved somewhere else and their tests do end up looking cleaner.

## `cy.get('button').contains('Login')`
In Cypress the element supports validations. In our framework those are not implemented yet. Even in Cypress' example they should be loaded from a translation file. We will do the same.

## `cy.get('button').contains('Login').click()`
Once the button has been identified and validated the click action is performed. In our implementation same thing is done inside the methods present inside the compoment. In Cypress' case the test is faster to write. In our case the test is easier to read because is more like BDD.

## `// open the login modal`
Observe the cypress comments. In our implementation the code is similar. Look inside `Test\Web\Features\buy_products.py`

## Where is the browser in Cypress?
The browser is only 1, somewhere global and everything goes it in the currest state. Note that Cypress actually states that multiple tabs or browsers should not be used inside a single test. Same idea as in our framework. Ours is global in dataBroker called `BROWSER`.

## Cypress validates some things automatically
So do we. Once a page is reached all the selectors that start with "a_" will be validated for existence.

## Cypress supports mocks
So does this framework. The current downside is that the Flask mock server has to be started manually as a process.

## Running multiple features
The approaches differ a bit between Cypress and our implementation. In their case is done like this https://docs.cypress.io/guides/cloud/smart-orchestration/parallelization#Grouping-by-spec-context .  The groupping is done by file. In our case is a for loop inside `runner.py` after the comment ```# load the method names from `/Tests/Web` that contain the keywords```. It receives a list of keywords and it creates a big list with all the methods that can be run. The current implementation is inspired from Behat and Cucumber where they even support regex to include or exclude words.

## Running in parallel
Not implemented at all yet.

## Data injection in the page inside the browser
Not implemented at all yet.

## Translations
Not implemented yet but the idea is to set up the repository in such a way that the translations will be loaded from the repo of the project.