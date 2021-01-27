# Modifying the `<title>` tag

## Call stack

```
\Magento\Framework\View\Result\Page::render
\Magento\Framework\View\Page\Config\Renderer::renderHeadContent
\Magento\Framework\View\Page\Config\Renderer::renderTitle
\Magento\Framework\View\Page\Config::getTitle
\Magento\Framework\View\Page\Title::get
\Magento\Framework\View\Page\Title::build
```
The HTML is actually output in `html/app/design/frontend/PavingDirect/default/Magento_Theme/templates/root.phtml`.
