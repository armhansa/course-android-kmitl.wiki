# Unit Testing
## Installing
เพิ่มลงใน build.gradle ในระดับของแอพ ดังนี้
1. เพิ่มลงในบรรทัดที่ 2
> apply plugin: 'jacoco'
2. เพิ่มลงในบรรทัดที่ 16
> debug {
>             testCoverageEnabled true
>         }
3. เพิ่งลงในบรรทัดที่ 27
> jacoco {
>     toolVersion = "0.7.4+"
> }
4. และสุดท้ายเพิ่มลงในล่างสุดของ build.gradle(app)
> task fullCoverageReport(type: JacocoReport) {
>     dependsOn 'createDebugCoverageReport'
>     dependsOn 'testDebugUnitTest'
>     reports {
>         xml.enabled = true
>         html.enabled = true
>     }

>     def fileFilter = ['**/R.class', '**/R$*.class', '**/BuildConfig.*', '**/Manifest*.*',
>                       '**/*Test*.*', 'android/**/*.*',
>                       '**/*_MembersInjector.class',
>                       '**/Dagger*Component.class',
>                       '**/Dagger*Component$Builder.class',
>                       '**/*_*Factory.class',
>                       '**/*ComponentImpl.class',
>                       '**/*SubComponentBuilder.class']
>     def debugTree = fileTree(dir: "${buildDir}/intermediates/classes/debug", excludes: fileFilter)
>     def mainSrc = "${project.projectDir}/src/main/java"

>     sourceDirectories = files([mainSrc])
>     classDirectories = files([debugTree])
>     executionData = fileTree(dir: "$buildDir", includes: [
>             "jacoco/testDebugUnitTest.exec",
            > "outputs/code-coverage/connected/*coverage.ec"
>     ])
> }

## คำสั่งต่างๆที่ใช่ใน Terminal
1. gradlew fullCoverageReport
    ใช้ในการสร้าง Report เพื่อดูว่าการ Unit Test ได้ Coverage กี่ %
2. gradlew tasks
    ใช้ในการเรียกดูว่ามี Tasks ไหนรันอยู่บ้าง
3. gradlew testDebugUnitTest
    ใช้เพื่อรันตัวดีบักขึ้นมา จะได้ข้อมูลของ Coverage อีกแบบ

## ตำแหน่งไฟล์สำคัญต่างๆใน Unit Test



**Monkey Test**
**โค๊ดอยู่ใน link การบ้าน**
