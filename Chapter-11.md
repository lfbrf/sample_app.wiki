# 11.1.1  
## 1) Verify that the test suite is still green.  
### A: Yes, it`s still green  
    Started with run options --seed 24669  
    38/38: [=================================] 100% Time: 00:00:11, Time: 00:00:11  
    Finished in 11.44614s  
    38 tests, 163 assertions, 0 failures, 0 errors, 0 skips    
    luiz 19:25 :~/sample_app  (account-activation)   
## 2) Why does Table 11.2 list the _url form of the named route instead of the _path form? Hint: We’re going to use it in an email.  
### A: It`s becouse when use email for example, use _url so return the absolute path, but while use a _path return the relative path.
