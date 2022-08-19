## Methods
### API resource: `\hachkingtohach1\terminator\api\TerminatorAPIBackend`
```php
    public static function getInstance() :TerminatorAPIBackend;

    public function isBypass(string $display, int $hackType, string $subType = "") :bool;

    public function getViolations(string $display, int $hackType, string $subType = "") :float;

    public function addViolations(string $display, int $hackType, float $float, string $subType = "") :void;

    public function setViolations(string $display, int $hackType, float $float, string $subType = "") :void;

    public function setVerbose(string $display, bool $data) :void;

    public function hasVerbose(string $display) :bool;

    public function failed(PlayerAPI $player = null, string $display, string $friendlyName, int $hackType, string $subType = "", float $vl = 1.0) :void;
```