# Supported steps

## Navigation

### Setting browser location 

**Type:** `Automation`

Sets the browser location to the provided url.

**Step**

```gherkin
When I am at "<url>"
```

| variable | description       | example                  |
|----------|-------------------|--------------------------|
| url      | A well-formed url | `http://localhost:8080/` |

### Checking browser location

**Type:** `Assertion`

Checks if the browser location is at the provided url.

**Step**

```gherkin
Then I should be at "<url>"
```

| variable | description       | example                       |
|----------|-------------------|-------------------------------|
| url      | A well-formed url | `http://localhost:8080/login` |

### Following links

**Type:** `Automation`

Clicks a link based on it's anchor text.

**Step**

```gherkin
When I click the "<anchorText>" link
```

| variable   | description       | example                       |
|------------|-------------------|-------------------------------|
| anchorText | The anchor text   | `About us`                    |

**Target HTML**
```html
<a href="/about">About us</a>
```

## User interaction

### Click any element on the page

**Type:** `Automation`

Click any element given it's CSS or XPath selector.

```gherkin
When I click the "<selector>"
```

| variable | description               | examples          |
|----------|---------------------------|-------------------|
| selector | The css or xpath selector | `td:nth-child(3)` |

**Target HTML**
```html
<table>
  <tr>
    <td>A</td>
    <td>B</td>
    <td>C</td>  <!-- clicked -->
  </tr>
</table>
```

## Forms

### Submit the current form

**Type:** `Automation`

To be used in combination with setting form fields. Will submit the form that the driver is **currently in**

```gherkin
When I submit the form
```

### Text inputs

The `descriptor` priority is as follows:

1. CSS or XPath selector
2. Name attribute value
3. Surrounding `<label>` text

#### Check text input value

**Type:** `Assertion`

Will check if the input field's current value is the expected value.

```gherkin
Then the "<descriptor>" input should be "<value>"
```

| variable   | description          | examples                                          |
|------------|----------------------|---------------------------------------------------|
| descriptor | The input descriptor | `[name='first_name']`, `first_name`, `First name` |
| value      | The input selector   | `Bob`                                             |

**Target HTML**
```html
<label>
  First name
  <input name="first_name" type="text" value="Bob">
</label>
```

#### Set text input

**Type:** `Automation`

Will set an input field's value. 

```gherkin
When I enter "<value>" into the "<descriptor>" field
```

| variable   | description          | examples                                          |
|------------|----------------------|---------------------------------------------------|
| value      | The input selector   | `Bob`                                             |
| descriptor | The input descriptor | `[name='first_name']`, `first_name`, `First name` |

**Target HTML**
```html
<label>
  First name
  <input name="first_name" type="text">
</label>
```

### Checking if a field is required

**Type:** `Assertion`

Checks whether a field is or is not required.

**Step**
```gherkin```
Then the "<descriptor>" field is (not) required
```

| variable   | description          | examples                           |
|------------|----------------------|------------------------------------|
| descriptor | The input descriptor | `name=['email']`, `email`, `Email` |

```gherkin```
Then the "email" field is required
 And the "description" field is not required
```

**Target HTML**
```html
<label>
  Email
  <input name="email" type="email" required>
</label>
<label>
  Description
  <input name="description" type="text" >
</label>
```


### Checking a dropdown's contained values

**Type:** `Assertion`

Checks whether a dropdown contains specific values or not.

**Step**
```gherkin```
Then "<descriptor>" should (not) have the value(s): "<values>"
```

| variable   | description                      | examples                              |
|------------|----------------------------------|---------------------------------------|
| descriptor | The input descriptor             | `name=['colors']`, `colors`, `Colors` |
| values     | A comma separated list of values | `Red, Yellow, Blue`                   |

```gherkin```
Then "colors" should have the values: "Red, Yellow, Blue"
 And "colors" should not have the value: "Transparent"
```

**Target HTML**
```html
<label>
  Colors
  <select name="colors">
    <option value="red">Red</option>
    <option value="yellow">Yellow</option>
    <option value="blue">Blue</option>
  </select>
</label>
```
