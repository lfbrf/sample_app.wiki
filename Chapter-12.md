# 12.1.1
## 1) Verify that the test suite is still green.   
  ### A: 
                        Started with run options --seed 42512   
                         40/40: [=================================] 100% Time: 00:00:11, Time: 00:00:11
                        Finished in 11.82033s
                        40 tests, 185 assertions, 0 failures, 0 errors, 0 skips
                        luiz 20:14 :~/sample_app  (password-reset) 

## 2) Why does Table 12.1 list the _url form of the edit named route instead of the _path form? Hint: The answer is the same as for the similar account activations exercise (Section 11.1.1.1).   
   ### A: It's becouse with _path returns a relative path that was needed, while _url returns absolute path.

# 12.1.1  
## 1) Why does the form_for in Listing 12.4 use :password_reset instead of @password_reset?  
   ### A: Use the @ only when call to a model.  