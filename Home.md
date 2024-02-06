
# CreateLoadingPage:
   Description:dom element id to build in, loading graphics url;
               create dom element for graphics;
               create dom element for text;
# GetCategoryData:
  Description:API Url;
  Send request to API url;
  When receive data, then convert data to readable format;
  send data to receiveCategoryData.
# ReceiveCategoryData:
  Description:data
  if data as expected, send data to BuildNavBar;
  else
  send to errorSystem.
            
