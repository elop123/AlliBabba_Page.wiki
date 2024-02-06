# CreateProductPage
  Dependencies: user interaction with click function
  
  create dom element for category
  create dom element for subcategory
  create dom element for products
# GetCategoryData:
  Dependencies: API url
  send request to API url
  when receive data, then convert data to a readable format
  send data to receiveCategoryData
# ReceiveCategoryData:
  Dependencies: data
  if data as expected, send data to BuildProduct
  else
  send to errorSystem