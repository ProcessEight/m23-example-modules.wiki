# Configure the TinyMCE WYSIWYG editor

## On the edit product page

The `description` field is an attribute with the `frontend_input_type` of `wysiwyg`.

The configuration for the wysiwyg editor is defined in `\Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\Eav::customizeWysiwyg`:

```php
    /**
     * Add wysiwyg properties
     *
     * @param ProductAttributeInterface $attribute
     * @param array $meta
     * @return array
     */
    private function customizeWysiwyg(ProductAttributeInterface $attribute, array $meta)
    {
        if (!$attribute->getIsWysiwygEnabled()) {
            return $meta;
        }

        $meta['arguments']['data']['config']['formElement'] = WysiwygElement::NAME;
        $meta['arguments']['data']['config']['wysiwyg'] = true;
        $meta['arguments']['data']['config']['wysiwygConfigData'] = [
            'add_variables' => false,
            'add_widgets' => false,
            'add_directives' => true,
            'use_container' => true,
            'container_class' => 'hor-scroll',
        ];

        return $meta;
    }
```

That method is called by `\Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\Eav::setupAttributeMeta`. To modify any of the properties defined in `\Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\Eav::customizeWysiwyg`, we'll need to plugin to the former because the latter has `private` visibility:

```xml
// html/app/code/VendorName/ModuleName/etc/adminhtml/di.xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">
    <type name="Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\Eav">
        <plugin sortOrder="10"
                name="pavingDirectProductPageLayoutEav"
                type="PavingDirect\ProductPageLayout\Plugin\Ui\DataProvider\Product\Form\Modifier\EavPlugin"/>
    </type>
</config>
```

```php
<?php

declare(strict_types=1);

namespace VendorName\ModuleName\Plugin\Ui\DataProvider\Product\Form\Modifier;

class EavPlugin
{
    /**
     * Enables the display of the 'Insert Widgets' button
     * 
     * @param \Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\Eav $subject
     * @param array                                                      $result
     *
     * @return array
     */
    public function afterSetupAttributeMeta(
        \Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\Eav $subject,
        array $result
    ) : array {
        if (isset($result['arguments']) && $result['arguments']['data']['config']['code'] === "description") {
            $result['arguments']['data']['config']['wysiwygConfigData']['add_widgets'] = true;
        }

        return $result;
    }
}
```

This example enables the display of the 'Insert Widgets' button.
