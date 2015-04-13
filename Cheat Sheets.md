# Magento 

Adding CSS files

```xml
<reference name="head">
  <action method="addItem">
    <type>skin_css</type>
    <name>css/file.css</name>
    <params />
  </action>
```

Adding JS files

Adding/Removing Blocks

```xml
<!-- Removing Block from old parent -->
<reference name="old_parent">
  <action method="unsetChild">
    <name>block_name</name>
  </action>
</reference>
<!-- Now adding it to new parent -->
<reference name="new_parent">
  <action method="insert">
    <name>block_name</name>
  </action>
</reference>
```

Insert CMS Block

```xml
<!-- Inserting CMS block -->
<block type="cms/block" name="relevant_name">
  <action method="setBlockId">
    <block_id>block_identifier</block_id>
  </action>
</block>
```

Changing Page/Block Templates

```xml
<!-- Insert template file -->
<block type="cms/template" name="relevant_name" template="page/html/template_file.phtml"/>
```

```xml
<!-- Change page template -->
<reference name="root">
  <action method="setTemplate">
    <template>page/template_file.phtml</template>
  </action>
</reference>
```

Useful PHP functions
--------------------

### General Store-Related Functions 

URL 관련 

```php
// base URL 구하기 . 예) http://shop.com/
Mage::getBaseUrl();

// base Directory 구하기 
Mage::getBaseDir();

// store URL 구하기 예) http://shop.com/
Mage::getBaseUrl(Mage_Core_Model_Store::URL_TYPE_WEB);

// secure URL 구하기
Mage::getStoreConfig(Mage_Core_Model_Store::XML_PATH_SECURE_BASE_URL);

// skin URL 구하기. 예) http://shop.com/skin/
Mage::getBaseUrl(Mage_Core_Model_Store::URL_TYPE_SKIN);

// media URL 구하기. 예) http://shop.com/media/
Mage::getBaseUrl(Mage_Core_Model_Store::URL_TYPE_MEDIA); 

// javascript URL 구하기. 예) http://shop.com/js/
Mage::getBaseUrl(Mage_Core_Model_Store::URL_TYPE_JS);

// 현재 페이지 URL 구하기 
Mage::helper('core/url')->getCurrentUrl();

// skin URL 구하기
$this->getSkinUrl('images/file.jpg');

// secure skin URL 구하기
$this->getSkinUrl('images/imagename.gif', array('_secure'=>true));
```

> ```Mage::getBaseUrl()```과 ```Mage::getBaseUrl(Mage_Core_Model_Store::URL_TYPE_WEB);```은 보통
> 결과가 같지만 다를 수 있다.


Referer 구하기

```php
echo Mage::app()->getRequest()->getServer('HTTP_REFERER');
```

URL Parameters 구하기

```php
$params = Mage::app()->getRequest()->getParams();
$params = Mage::app()->getRequest()->getParam('name');
```


```php
$text = $this->__('Content');
```

### Product Related Functions

Get Product

```php
// Get product by ID
$_product = Mage::getModel('catalog/product')->load($product_id);

// Get product by SKU
$_product = Mage::getModel('catalog/product')->loadByAttribute('sku', $product_sku);
```

Get Current Product

```php
$currentProduct = Mage::registry('current_product');
```

Get product collection

```php
$collection = Mage::getModel('catalog/product')->getCollection();
```

Get product collection by filtering EAV collections

```php
$collection = Mage::getModel('catalog/product')->getCollection()
    ->addAttributeToFilter('some_attribute', $filter);
```

Get product collection by filtering Non-EAV collections

```php
$collection = Mage::getModel('catalog/product')->getCollection()
    ->addFieldToFilter('some_attribute', $filter);
```

Get product collection and add all available attributes to the collection

```php
$collection = Mage::getModel('catalog/product')->getCollection()
    ->addAttributeToSelect('*');
```

Get product collection and select the attributes that we want to retrieve in our collection

```php
$collection = Mage::getModel('catalog/product')->getCollection()
    ->addAttributeToSelect('some_attribute');
```

Get product collection by category id

```
$category = Mage::getModel('catalog/category')->load($caegory_id);
$collection = $category->getProductCollection();
```

Get product collection based on the category id and filter by attribute option id

```
$collection = Mage::getModel('catalog/product')->getCollection()
    ->addAttributeToSelect('*')
    ->addAttributeToFilter(
        $attributeCode,
        array(
            'eq' => Mage::getResourceModel('catalog/product')
                ->getAttribute($attributeCode)
                ->getSource()
                ->getOptionId($attributeOptionId)
        ))
    ->joinField('category_id', 'catalog/category_product', 'category_id', 'product_id = entity_id', null, 'left')
    ->addAttributeToFilter('category_id', $categoryId);

$collection->getSelect()->group('e.entity_id');
```

상품 이미지

```php
$this->helper('catalog/image')->init($_product, $_image_attribute_name)->keepFrame(false) // if true, will ensure that image has dimensions in $width/$height
    ->constrainOnly(true) // if true, will ensure that image's height or width do not exceed its actual width or height
    ->keepAspectRatio(true) // if true, will guarantee that image's height, width ratio remain intact
    ->resize($_image_width, $_image_height); // parameters given there are used for as lengths for width and height.
```

Is product available for sale

```php
if ($_product->isSaleable()) {
// do something
}
```



### Category Related Functions

현재 커테고리 구하기 

```php
$category = Mage::getModel('catalog/layer')->getCurrentCategory()
// or
$category = Mage::registry('current_category');
```

ID로 커테고리 구하기

```php
$category = Mage::getModel('catalog/category')->load($category_id);
```

Get root category

```php
Mage::app()->getStore()->getRootCategoryId();
```

커테고리 정보

```php
echo $category->getEntityId();
echo $category->getName();
echo $category->getUrl();
```

Get category attributes

```php
$data = Mage::getResourceModel('catalog/category')->getAttributeRawValue($categoryId, "sub_tabs", Mage::app()->getStore()->getId());
```


### Cart/Checkout-Related Functions 

카트에 담긴 전체 제품수 구하기 

```php
<?php $_cartQty = $this->getSummaryCount()? $this->getSummaryCount() : 0 ?>
```

카트에 최근 추가된 제품 루핑돌기 

```php
<?php $_items = $this->getRecentItems() ?>
<?php if(count($_items)): ?>
    <?php foreach($_items as $_item): ?>
        <?php echo $this->getItemHtml($_item) ?>
    <?php endforeach; ?>
<?php else: ?>
    <?php echo $this->__('You have no items in your shopping cart.') ?>
<?php endif ?>
```

카트에 추가된 제품의 subtotal???

```php
<?php echo Mage::helper('checkout')->formatPrice($this->getSubtotal()) ?>
```

```php
<?php echo $this->getCheckoutUrl() ?> // Generates Checkout page URL
<?php echo $this->getUrl('checkout/cart'); ?> // Generates Cart page URL
```

### Customer

Check if customer logged in

```php
$logged_in = Mage::getSingleton('customer/session')->isLoggedIn();
```

Get logged in customer

```php
// Get customber ID
Mage::getSingleton('customer/session')->getCustomerId();

// Get customer
Mage::getSingleton('customer/session')->getCustomer();
```

Get customer info

```php
$customer->getId();
$customer->getCustomerGroupId();
$customer->getName();
$customer->getEmail();
$customer->getDefaultBilling();
$customer->getPrimaryBilling();
```




### Static Blocks

Get static blocks

```php
echo $this->getLayout()->createBlock('cms/block')->setBlockId('maintenance_page')->toHtml();
// or
echo Mage::app()->getLayout()->createBlock('cms/block')->setBlockId('maintenance_page')->toHtml();
```

### Custom Variables

Get Custom Variables

```php
Mage::getModel('core/variable')->loadByCode('overnight_99_text')->getValue('plain');
```


### CMS Page-Related Functions

Get current CMS page

```php
Mage::registry('cms_page');
``` 

CMS pagens contents area에서 사용가능한 함수

homepage URL 구하기

```
{=store url=""=}
```

```
{=skin url='images/imagename.jpg'=}
```

> ```$this->getSkinUrl('images/imagename.jpg');``` 과 동일하지만 CMS page에서는 
> 사용못함

```
{=store url='mypage.html'=}
```

> ```$this->getUrl('mypage.html');```과 동일 

```
{=media url='/imagename.jpg'=}
```

```
{{block type="cms/block" block_id="your_block_identifier" template="cms/content.phtml"}}
```

### Cache

```php
// Load cache object
$cache = Mage::app()->getCache();

// Save item to cache
$cache->save($string, $key, array($tag), $lifetime);

// Load item from cache
$cache->load($key);

// Remove item from cache
$cache->remove($key);

// Mass removal from cache
$cache->clean(array($tag));
```

### Session

```php
// Set item to session
Mage::getSingleton('core/session')->setMyValue($myValue);

// Load item from session
$myValue = Mage::getSingleton('core/session')->getMyValue();

// Remove item from session
Mage::getSingleton('core/session')->unsMyValue();
```

### Snippets

Save Log to Custom File

```php
Mage::log('Your Log Message', Zend_Log::INFO, 'your_log_file.log');
```

Get configuration variable

```php
Mage::getStoreConfig('[MODULE]/[SECTION]/[FIELD]', $storeId)
```

Convert to currency format

```php
Mage::helper('core')->currency($value, true, false);
```


Reference
---------

[Frequently Used Functions in Magento Development](http://code.tutsplus.com/articles/frequently-used-functions-in-magento-development--cms-22458)

[The Official Cheat Sheet for Magento Developers](http://www.beckindesigns.com/the-official-cheat-sheet-for-magento-developers/)

[Magento Cheat Sheets](http://ng9design.com/ecommerce-tutorials/magento-tutorials/magento-cheat-sheet/)

[Magento Cheat Sheets](http://www.richdynamix.com/mcheat)

[Magento Events Cheat Sheet
(1.8)](https://www.nicksays.co.uk/magento-events-cheat-sheet-1-8/)
