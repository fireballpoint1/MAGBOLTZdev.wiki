# Translation Methodology

* After using change.py the if statements will become of 2 types:
   * `if(condition) something`  This should become :
    
    `if(condition):`<br>
    &nbsp;&nbsp;&nbsp;&nbsp;`    something    `

   * `if(condition)`<br>
      `:            `<br>
      `something    `<br>
      `soomething   `<br>
      `#endif       `

      which should become <br>
    `if(condition):`<br>
     &nbsp;&nbsp;&nbsp;&nbsp; `something`<br>
     &nbsp;&nbsp;&nbsp;&nbsp; `something`<br>
     &nbsp;&nbsp;&nbsp;&nbsp; `#endif`<br>



