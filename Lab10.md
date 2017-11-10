# Unit Testing
## Installing
เพิ่มลงใน build.gradle ในระดับของแอพ ดังนี้
1. เพิ่ม
> apply plugin: 'jacoco' < ลงในบรรทัดที่ 2
2. เพิ่ม
> debug {
            testCoverageEnabled true
        }<