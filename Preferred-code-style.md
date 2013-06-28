This document outlines a few generic rules how the Datawrapper code should look like.

## PHP

* [BSD KNF style indentation](http://en.wikipedia.org/wiki/Indent_style#BSD_KNF_style)!
* One blank line before new class functions
* No ending PHP tag ?> 
* Indentation using four spaces

**PLAIN WRONG:**
```php
<?php
class DatawrapperPlugin_Foo extends DatawrapperPlugin
{
  public function init()
  {
    DatawrapperTheme::register($this, $this->getMeta());
  }
}
?>
```

**STILL WRONG:**
```php
<?php
class DatawrapperPlugin_Foo extends DatawrapperPlugin {
  public function init() {
    DatawrapperTheme::register($this, $this->getMeta());
  }
}
?>
```

**GETTING BETTER:**
```php
<?php

class DatawrapperPlugin_Foo extends DatawrapperPlugin {

    public function init() {
        DatawrapperTheme::register($this, $this->getMeta());
    }

}
```

**YOU GOT IT:**
```php
<?php

/*
 * This plugin registers a new theme for XYZ.
 */
class DatawrapperPlugin_Foo extends DatawrapperPlugin {

    public function init() {
        DatawrapperTheme::register($this, $this->getMeta());
    }

}
```