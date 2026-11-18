{{ instruction_p_what }}

### {{ instruction_h3_start }}

{{ placeholder_instruction_start_steps }}

### {{ instruction_h3_script }}

{{ instruction_p_script }}

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

{{ instruction_p_script_find }}

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

{{ placeholder_instruction_script_notes }}

### {{ instruction_h3_requirements }}

{{ placeholder_instruction_requirements }}

### {{ instruction_h3_faq }}

{{ placeholder_instruction_faq }}

{{ instruction_p_more }}
