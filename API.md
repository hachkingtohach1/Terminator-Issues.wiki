## Methods

```php
public static function getInstance() :TerminatorAPIBackend;

public function isBypass(string $display, int $hackType) :bool;

public function getViolations(string $display, int $hackType) :int;

public function setViolations(string $display, int $hackType, int $int) :void;

public function setVerbose(string $display, bool $data) :void;

public function hasVerbose(string $display) :bool;

public function failed(Player $player = null, string $display, string $message, int $hackType) :void;
```