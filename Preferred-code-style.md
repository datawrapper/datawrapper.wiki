This document outlines a few generic rules how the Datawrapper code should look like.

## PHP

* One blank line before new class functions
* No ending PHP tag ?> 
* Indentation using four spaces

WRONG:
```php
<?php
class DatawrapperPlugin_Foo extends DatawrapperPlugin {
    public function init() {
        DatawrapperTheme::register($this, $this->getMeta());
    }
}
?>
```

RIGHT:
```php
<?php

class DatawrapperPlugin_Foo extends DatawrapperPlugin {

    public function init() {
        DatawrapperTheme::register($this, $this->getMeta());
    }

}
```