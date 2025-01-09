## SDK Configuration:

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

 * We should see the 'focus' event fire whenever focusing in on the search bar 
   * [trackInputFocus](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC15trackInputFocus10searchTerm17completionHandlerySS_yAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/behavior?...&action=focus`
 * We should see a network event containing:
   * text within the search bar (`term` query string parameters)
<kbd>
<img width="1000" alt="Screen Shot 2021-04-15 at 8 58 08 AM" src="https://user-images.githubusercontent.com/45833304/114925940-9736fe00-9de4-11eb-9fa6-d7730fee9f8e.png">
</kbd>

# Validate Selecting an Autocomplete Suggestion

 * We should see the 'autocomplete select' event fire when selecting a suggestion in the autocomplete
   * [trackAutocompleteSelect](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC05trackB6Select10searchTerm13originalQuery11sectionName5group8resultID17completionHandlerySS_S2SAA8CIOGroupCSgSSSgyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/autocomplete/[term]/select`
 * We should see a network event containing:
   * term from the search bar (`original_query` query string parameters)
<kbd>
<img width="1000" alt="Screen Shot 2021-04-15 at 8 58 46 AM" src="https://user-images.githubusercontent.com/45833304/114925938-969e6780-9de4-11eb-9cab-e310d6c2d89e.png">
</kbd>

# Validate Submitting a Search

 * We should see the search submit event fire when submitting a search term
   * [trackSearchSubmit](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC17trackSearchSubmit10searchTerm13originalQuery5group17completionHandlerySS_SSAA8CIOGroupCSgyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/autocomplete/[term]/search`
 * We should see a network event containing:
   * search term (`original_query` query string parameters)
<kbd>
<img width="1000" alt="Screen Shot 2021-04-15 at 8 58 57 AM" src="https://user-images.githubusercontent.com/45833304/114925936-969e6780-9de4-11eb-813f-ace5d3a54473.png">
</kbd>

# Validate Search Result Loaded

 * We should see the 'search result loaded' event fire when landing on a search page
   * [trackSearchResultsLoaded](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC24trackSearchResultsLoaded10searchTerm11resultCount11customerIDs17completionHandlerySS_SiSaySSGSgyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/behavior?...&action=search-results`
 * We should see a network event containing:
   * search term (`term` query string parameters)
   * total number of results (`result_count` query string parameters)
<kbd>
<img width="1000" alt="Screen Shot 2021-04-15 at 8 59 07 AM" src="https://user-images.githubusercontent.com/45833304/114925926-92724a00-9de4-11eb-9d95-0680cee271cb.png">
</kbd>

# Validate Search Result Clicked

 * We should see the 'search result click' event fire clicking on a item on a search page
   * [trackSearchResultClick](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC22trackSearchResultClick8itemName10customerID09variationK010searchTerm07sectionI006resultK017completionHandlerySS_S2SSgA3LyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/autocomplete/[term]/click_through`
 * We should see a network event containing:
   * item's name (`name` query string parameters)
   * item's id (`customer_id` query string parameters)
<kbd>
<img width="1000" alt="Screen Shot 2021-04-15 at 11 55 58 AM" src="https://user-images.githubusercontent.com/45833304/114925935-956d3a80-9de4-11eb-81f9-a0081d0a186f.png">
</kbd>

# Validate Browse Result Loaded

 * We should see the 'browse result loaded' event fire when landing on a browse page
   * [trackBrowseResultsLoaded](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC24trackBrowseResultsLoaded10filterName0H5Value11resultCount0K2ID17completionHandlerySS_SSSiSSSgyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/v2/behavioral_action/browse_result_load`
 * We should see a network event containing:
   * event's filter name (`filter_name` request payload)
   * event's filter value (`filter_value` request payload)
   * total number of results (`result_count` request payload)
<kbd>
<img width="1000" alt="Screen Shot 2021-04-14 at 5 11 23 PM" src="https://user-images.githubusercontent.com/45833304/114898876-5bda0680-9dc7-11eb-8d98-f49bf3a44a42.png">
</kbd>

# Validate Browse Result Clicked

 * We should see the 'browse result click' event fire when clicking on a item on a browse page
   * [trackBrowseResultClick](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC22trackBrowseResultClick10customerID09variationI010filterName0K5Value20resultPositionOnPage07sectionL00nI017completionHandlerySS_SSSgS2SSiSgA2MyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/v2/behavioral_action/browse_result_click`
 * We should see a network event containing:
   * event's filter name (`filter_name` request payload)
   * event's filter value (`filter_value` request payload)
   * item's id (`item_id` request payload)
   * item's position in the item grid (`result_position_on_page` request payload)
<kbd>
<img width="1000" alt="Screen Shot 2021-04-14 at 5 11 47 PM" src="https://user-images.githubusercontent.com/45833304/114898867-5977ac80-9dc7-11eb-9579-3acc789ae9c2.png">
</kbd>

# Validate Recommendation Result View

 * We should see the 'recommendation result view' event fire when the user scrolls past a recommendation carousel/pod.
   * [trackRecommendationsResultsView](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC30trackRecommendationResultsView5podID03numF6Viewed10resultPage0L5Count11sectionName0lI017completionHandlerySS_SiSgA2LSSSgAMyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/v2/behavioral_action/recommendation_result_view`
 * We should see a network event containing:
   * event's pod id (`pod_id` request payload)
   * number of results viewed (`num_results_viewed` request payload)
<kbd>
<img width="1000" alt="Screenshot 2024-02-08 at 10 46 01 PM" src="https://github.com/Constructor-io/constructorio-client-swift/assets/57369888/6c23a56d-b9f9-4d8d-a6bc-7228a2ec2414">
</kbd>

# Validate Recommendations Result Clicked

 * We should see the 'recommendations result click' event fire when clicking on a recommendation item.
   * [trackRecommendationResultClick](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC30trackRecommendationResultClick5podID08strategyI008customerI009variationI017numResultsPerPage06resultP00Q5Count0q10PositionOnP011sectionName0qI017completionHandlerySS_SSSgSSAPSiSgA3q2PyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/v2/behavioral_action/recommendation_result_click`
 * We should see a network event containing:
   * event's pod id (`pod_id` request payload)
   * item's id (`item_id` request payload)
<kbd>
<img width="1000" alt="Screenshot 2024-02-08 at 10 39 45 PM" src="https://github.com/Constructor-io/constructorio-client-swift/assets/57369888/00d1db06-0bff-4663-81ef-8cd90f0ff026">
</kbd>

# Validate Add to Cart

 * We should see the 'conversion' event fire when adding an item to the cart
   * [trackConversion](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC15trackConversion8itemName10customerID09variationI07revenue10searchTerm07sectionG014conversionType17completionHandlerySS_S2SSgSdSgA3MyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/v2/behavioral_action/conversion`
 * We should see a network event containing:
   * item's name (`item_name` request payload)
   * item's id (`item_id` request payload)
   * variation id if available (`variation_id` request payload)
       * This is the id of the selected variation that was added to cart
   * item's price (`revenue` request payload)
   * conversion type (`type` request payload)
   * The search term that lead to a conversion (`search_term` request payload)
       * Defaults to `TERM_UNKNOWN` if nothing is specified
<kbd>
<img width="1000" alt="Screenshot 2025-01-08 at 6 40 28 PM" src="https://github.com/user-attachments/assets/16c0929d-b3aa-485d-a1a6-79201b6197e8" />
</kbd>

# Validate Purchase

 * We should see the 'purchase' event fire when making a purchase
   * [trackPurchase](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC13trackPurchase11customerIDs11sectionName7revenue7orderID17completionHandlerySaySSG_SSSgSdSgAKyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/v2/behavioral_action/purchase`
 * We should see a network event containing: 
   * items being purchased (`items` request payload)
   * total cost (`revenue` request payload)
   * order id (`order_id` request payload)

# Validate Item Detail Load

 * We should see the 'item_detail_load' event fire when visiting a product detail page.
   * [trackItemDetailLoad](https://constructor-io.github.io/constructorio-client-swift/Classes/ConstructorIO.html#/s:23ConstructorAutocomplete0A2IOC19trackItemDetailLoad10customerID8itemName09variationI007sectionK03url17completionHandlerySS_S2SSgA2KyAA20TrackingTaskResponseCcSgtF)
   * `https://ac.cnstrc.com/v2/behavioral_action/item_detail_load`
 * We should see a network event containing: 
   * total cost (`revenue` request payload)
   * order id (`order_id` request payload)
   * items being purchased (`items` request payload)
<pre> items: [
           { 
             item_id: '6501SB', // Required - Product ID 
             variation_id: '387758'. // Optional - Variation ID
           },
           {
             item_id: 'SB82',
             variation_id: '386874',
           },
           . . .
         ] </pre>