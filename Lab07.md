# Retrofit

เป็นตัวช่วยในการต่อ Internet
ใช้ JSON ช่วยในการเขียน

Android จะมีการทำงานในพื้นหลัง ทำให้กินแบต
*Android Orio เปลี่ยนการทำงานไปแล้ว ต้องปรับเปลี่ยนใหม่ แต่ทำให้ลดการใช้แบต

## ภาคปฏิบัติ
เพิ่ม permission ใน  androidManifest
สร้าง Interface ใน package api
เพื่อ link กับ json ของเรา

Interface Api: 

    String BASE = "https://us-central1-retrofit-course.cloudfunctions.net";
    @GET("/getProfile")
    Call<UserProfile> getProfile(@Query("user") String user);

method in MainActivity: 
    
    private void getUserProfile(final String userName) {
        OkHttpClient client = new OkHttpClient
                            .Builder()
                            .build();
        Retrofit retrofit = new Retrofit
                .Builder()
                .client(client)
                .baseUrl(LazyInstagramApi.BASE)
                .addConverterFactory(
                        GsonConverterFactory.create())
                .build();
        LazyInstagramApi lazyInstagramApi =
                retrofit.create(LazyInstagramApi.class);
        Call<UserProfile> call = lazyInstagramApi.getProfile(userName);
        call.enqueue(new Callback<UserProfile>() {
            @Override
            public void onResponse(Call<UserProfile> call, Response<UserProfile> response) {
                if(response.isSuccessful()) {
                    UserProfile userProfile = response.body();
                    TextView textView = (TextView) findViewById(R.id.txtUsername);
                    textView.setText("@"+userProfile.getUser());
                }
            }

            @Override
            public void onFailure(Call<UserProfile> call, Throwable t) {

            }
        });
    }

Add in build.gradle (Project:..) : 
    mavenCentral()
    maven { url 'https://maven.google.com' }

Add in build.gradle (app:..) : 
    // edit image
    compile 'com.github.bumptech.glide:glide:4.1.1'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.1.1'

Grid Use RecyclerView : 

// For use grid (RecyclerView)
    compile 'com.android.support:recyclerview-v7:26.1.0'

    compile 'com.android.support:appcompat-v7:26.+'
*(ต้อง version เดียวกัน)

