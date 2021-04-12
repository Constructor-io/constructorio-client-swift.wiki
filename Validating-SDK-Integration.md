## 

First setup Charles

## SDK Configuration:

Little not on 
Check an input focus event (`https://ac.cnstrc.com/behavior?...&action=focus`)

| Expectation | URL Parameters | Required |
|-|-|-|
| We should see the expected hostname  | defaults to `ac.cnstrc.com`| yes |
| We should see the expected API key | `key` in query string | yes |
| We should see segments to target search redirects | `us` in query string | highly suggested 
| We should see test name and test cells | `ef-testname=testcell` in query string | if A/B testing |

## User States and Personalization

Check an input focus event (`https://ac.cnstrc.com/behavior?...&action=focus`)

| Expectation | Details | Requirement  |
|-|-|-|
| We should see a user identifier for personalization when logged in | `ui` in query string | should be present |
| We should not see a user identifier for personalization when logged out | `ui` in query string | should be missing |

# Validate Input Focus

> * We should see the 'focus' event fire whenever focusing in on the search bar 
>   * `https://ac.cnstrc.com/behavior?...&action=focus`
> * We should see a network event containing:
>   * text within the search bar (`term` query string parameters)

# Validate Selecting a Autocomplete Suggestion

> * We should see the 'autocomplete select' event fire when selecting a suggestion in the autocomplete
>   * `https://ac.cnstrc.com/autocomplete/[term]/select`
> * We should see a network event containing:
>   * term from the search bar (`original_query` query string parameters)

# Validate Submitting a Search

> * We should see the search submit event fire when submitting a search term
>   * `https://ac.cnstrc.com/autocomplete/[term]/search`
> * We should see a network event containing:
>   * search term (`original_query` query string parameters)

# Validate Search Result Loaded

> * We should see the 'search result loaded' event fire when landing on a search page
>   * `https://ac.cnstrc.com/behavior?...&action=search-results`
> * We should see a network event containing:
>   * search term (`term` query string parameters)
>   * total number of results (`result_count` query string parameters)

# Validate Search Result Clicked

> * We should see the 'search result click' event fire clicking on a item on a search page
>   * `https://ac.cnstrc.com/autocomplete/[term]/click_through`
> * We should see a network event containing:
>   * item's name (`name` query string parameters)
>   * item's id (`customer_id` query string parameters)

# Validate Browse Result Loaded

> * We should see the 'browse result loaded' event fire when landing on a browse page
>   * `https://ac.cnstrc.com/v2/behavioral_action/browse_result_load`
> * We should see a network event containing:
>   * event's filter name (`filter_name` request payload)
>   * event's filter value (`filter_value` request payload)
>   * total number of results (`result_count` request payload)

# Validate Browse Result Clicked

> * We should see the 'browse result click' event fire when clicking on a item on a browse page
>   * `https://ac.cnstrc.com/v2/behavioral_action/browse_result_click`
> * We should see a network event containing:
>   * event's filter name (`filter_name` request payload)
>   * event's filter value (`filter_value` request payload)
>   * item's id (`item_id` request payload)
>   * item's position in the item grid (`result_position_on_page` request payload)

# Validate Add to Cart

> * We should see the 'conversion' event fire when adding an item to the cart
>   * `https://ac.cnstrc.com/autocomplete/[term]/conversion`
> * We should see a network event containing:
>   * item's name (`name` query string parameters)
>   * item's id (`customer_id` query string parameters)
>   * item's price (`revenue` query string parameters)

# Validate Purchase

> * We should see the 'purchase' event fire when making a purchase
>   * `https://ac.cnstrc.com/v2/behavioral_action/purchase`
> * We should see a network event containing: 
>   * items being purchased (`items` request payload)
>   * total cost (`revenue` request payload)
>   * order id (`order_id` request payload)