# [GPS](https://github.com/zoharch/Android2017May/tree/master/android/lesson17-30.10.17/GPS)

manifest.xml:
```java
 <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```
check permission and if there isn't alert dialog and send to settttings so the user grand permission for gps

```java
 private void startGettingLocations(){
        if(ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED){
            // no permission... need to ask!
            ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.ACCESS_FINE_LOCATION}, 1);
        }else{
            // permission already granted.
            manager = (LocationManager) getSystemService(Context.LOCATION_SERVICE);
            if(!manager.isProviderEnabled(LocationManager.GPS_PROVIDER)){
                new AlertDialog.Builder(this)
                        .setTitle("Your GPS is disabled.")
                        .setMessage("In order to use the app, please enable it")
                        .setIcon(android.R.drawable.ic_menu_mylocation)
                        .setPositiveButton("Enable GPS", new DialogInterface.OnClickListener() {
                            @Override
                            public void onClick(DialogInterface dialog, int which) {
                                Intent intent = new Intent(Settings.ACTION_LOCATION_SOURCE_SETTINGS);
                                startActivityForResult(intent, 1);
                            }
                        })
                        .setNegativeButton("Exit", new DialogInterface.OnClickListener() {
                            @Override
                            public void onClick(DialogInterface dialog, int which) {
                                finish();
                            }
                        })
                        .setCancelable(false)
                        .show();
            }else{
                listener = new MyLocationListener(this);
                manager.requestLocationUpdates(
                        LocationManager.GPS_PROVIDER,
                        1000,   // every second.
                        1,      // notify my app when the change is larger than one meter .
                        listener
                );
                working = true;
            }
        }
    }
```