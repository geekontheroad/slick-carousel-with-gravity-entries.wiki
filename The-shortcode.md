Currently, the shortcode offers several parameters, with four being required:

## Required Parameters:
**form_id:** _Specify the form ID from which entries should be fetched._
**name**: _Define the field ID for the name field in the form. This field is expected to be of the name type, with at least first and last name enabled._
**stars**: _This field ID corresponds to the survey rating field, where the choice values range from 1 to 5._
**text**: _This field ID represents the text or paragraph field that contains the review text._
**email** _This field ID represents the email and will be used to get the gravatar url_

**Shortcode example**: [gf_rating_carousel form_id=1 name=2 stars=3 text=4 email=5]

## Optional Parameters:
**company**: _This is the field ID of a text field that holds the company name._
**function**: _Specify the field ID of a text field that contains the function at the company._
**url**: _The field ID for a company website URL._
**page_size**: _Enter a number to define the desired number of entries to load._
**dark_mode**: _Set the value to "true" to display the carousel in dark mode._

**Shortcode example**:  [gf_rating_carousel form_id=1 name=2 stars=3 text=4 company=5 function=6 url=7 page_size=100 dark_mode=true]

## Conditional entries
Additionally, the shortcode allows for conditional loading of entries based on the value of a field within each entry. This enables the use of the same form to review different products, ensuring that each review appears on the relevant page.

Use case: add a select field to your form and populate it with all your products. In your shortcode you can use the conditional parameters to filter entries based on the product selection by the user.

### Conditional parameters:
**conditional** : _true or false, defaults to false_
**conditional_field **: _the id of the conditional field that you want to use_
**conditional_value **: _the value the field should match_

**Shortcode example**: [gf_rating_carousel form_id=1 name=2 stars=3 text=4 conditional=true conditional_field=5 conditional_value=product_one]

