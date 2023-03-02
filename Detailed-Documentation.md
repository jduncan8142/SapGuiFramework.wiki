# Flows Documentation

## Introduction to Flows
In SGF, Flows are the alias for the combination of Data, Actions, Results that make up the structure of a test case. Why Flows, well because the process for testing just flows from data into the process which is made up of actions or steps and produces a given result.

At a high level SGF shares the concept of Cases and Steps from BPTA. In SGF Cases and Steps are the underlying data structures which hold and help manage the test case data and results while the actions are performed by SGF. These structures very closely match the structure of the BPTA database tables for test cases and test steps. 

## Data Classes
### Case
_Properties_
```
* Name: str = field(default_factory=default_name)
* Description: str = field(default_factory=str) 
* BusinessProcessOwner: str = field(default_factory=default_business_process_owner)
* ITOwner: str = field(default_factory=default_it_owner)
* DocumentationLink: str = field(default_factory=str)
* CasePath: Path = field(default_factory=get_main_dir)
* LogConfig: LoggingConfig = field(default_factory=default_log_config)
* DateFormat: str = field(default_factory=default_date_format)
* ExplicitWait: float = field(default_factory=default_explicit_wait)
* ScreenShotOnPass: bool = False
* ScreenShotOnFail: bool = False
* FailOnError: bool = True
* ExitOnFail: bool = True
* CloseSAPOnCleanup: bool = True 
* System: str = field(default_factory=str)
* Steps: list[Step] = field(default_factory=list)
* Data: dict = None
* Status: ResultCase = field(default_factory=default_result)
* SapMajorVersion: Optional[int] = None
* SapMinorVersion: Optional[int] = None
* SapPatchLevel: Optional[int] = None
* SapRevision: Optional[int] = None
```

_functions_
```
    def default_explicit_wait() -> float:
        return 0.25
    
    def default_date_format() -> str:
        return "%m/%d/%Y"
    
    def default_name() -> str:
        return f"test_{datetime.now().strftime('%m%d%Y_%H%M%S')}"
    
    def default_business_process_owner() -> str:
        return "Business Process Owner"
    
    def default_it_owner() -> str:
        return "Technical Owner"
    
    def default_log_config() -> LoggingConfig:
       return LoggingConfig()
    
    def default_result() -> ResultCase:
        return ResultCase()
```

### Step
_properties_ 
```
    Action: str
    ElementId: str = field(default_factory=str)
    Args: list = field(default_factory=list)
    Kwargs: dict = field(default_factory=dict)
    Name: str = field(default_factory=str)
    Description: str = field(default_factory=str)
    ApplicationServer: Optional[str] = None
    Language: Optional[str]= None
    Program: Optional[str] = None
    ResponseTime: Optional[float] = None
    RoundTrips: Optional[int] = None
    ScreenNumber: Optional[str] = None
    SystemName: Optional[str] = None
    SystemNumber: Optional[int] = None
    SystemSessionId: Optional[str] = None
    Transaction: Optional[str] = None
    User: Optional[str] = None
    PyCode: Optional[str] = field(default_factory=str)
    Status: ResultStep = field(default_factory=default_status)
```

_functions_
```
    def default_status() -> ResultStep:
        return ResultStep()
```


### ResultCase
_properties_ 
```
* Result: Result = None
* FailedSteps: list = field(default_factory=empty_list_factory)
* FailedScreenShots: list = field(default_factory=empty_list_factory)
* PassedSteps: list = field(default_factory=empty_list_factory)
* PassedScreenShots: list = field(default_factory=empty_list_factory)
```

## Result Enum 
```
class Result(StrEnum):
    PASS = auto()
    FAIL = auto()
    WARN = auto()
```
