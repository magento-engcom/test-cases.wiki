1. Navigate to Admin.
2. Go to Stores > Attributes > Product.
3. Create new attribute with provided data and save it.
```
Default Label: attribute_1
Catalog Input Type for Store Owner: Dropdown
Manage Options (Values of Your Attribute): 
1. value_a
2. value_b
Use in Search: Yes
Visible in Advanced Search: Yes
Use in Layered Navigation: Filterable (with results)
```
4. Create new attribute with provided data and save it.
```
Default Label: attribute_2
Catalog Input Type for Store Owner: Dropdown
Manage Options (Values of Your Attribute): 
1. value_c
2. value_d
Use in Search: Yes
Visible in Advanced Search: Yes
Use in Layered Navigation: Filterable (with results)
```
5. Go to Stores > Attributes > Attribute Set.
6. Open Default attribute set.
7. Drag & drop attribute_1 and attribute_2 from Unassigned Attributes to Groups, save attribute set.
8. Go to Catalog > Products.
9. Add Simple product with provided data and save it.
```
Product Name: test_product 1 
Price: 100
Quantity: 100
Categories: test_category
attribute_1: value_a
attribute_2: value_c
```
10. Add Simple product with provided data and save it.
```
Product Name: test_product 2 
Price: 100
Quantity: 100
Categories: test_category
attribute_1: value_a
attribute_2: value_d
```
11. Add Simple product with provided data and save it.
```
Product Name: test_product 3 
Price: 100
Quantity: 100
Categories: test_category
attribute_1: value_b
attribute_2: value_c
```
12. Make reindex, flush cache via CLI(bin/magento indexer:reindex; bin/magento cache:flush).
13. Open test_category on the storefront. 
*Expected Result* 
```test_product 1, test_product 2, test_product 3 are visible. attribute_1 and attribute_2 filters are present in Shopping Options block.```
14. Select value_a from attribute_1 filter.
*Expected Result* 
```
Page reloaded. test_product 1 and test_product 2 are present on page. test_product 3 is absent.
```
15. Select value_c from attribute_2 filter.
*Expected Result* 
```
Page reloaded. test_product 1 is present on page. test_product 2 and test_product 3 are absent.
```
16. Remove attribute_1: value_a filter.
*Expected Result* 
```
Page reloaded. test_product 1 and test_product 3 are present on page. test_product 2 is absent.
```
17. Enter "test_product" in quick search field, press Enter button.
*Expected Result* 
```
test_product 1, test_product 2, test_product 3 are visible. attribute_1 and attribute_2 filters are present in Shopping Options block.
```
18. Repeat steps 14-16.
19. Open Advanced Search page.
*Expected Result*
```
attribute_1 and attribute_2 fields are present.
```
20. Set value_a for attribute_1 field and value_c for attribute_2 field, click Search.
*Expected Result*
```
Search Results page is opened. test_product 1 is present on page. test_product 2 and test_product 3 are absent.
```
