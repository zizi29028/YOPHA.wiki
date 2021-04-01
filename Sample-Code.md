**Load Database**

          mReference = mDatabase.getInstance().getReference().child("pharmacy");
        mReference.addValueEventListener(new ValueEventListener() {
            int count = 1;
            @Override
            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                for(DataSnapshot messageData : dataSnapshot.getChildren()){

                    String msg2 = messageData.getValue().toString();
                    if(msg2.length() < 20) break;

                    int num =  msg2.indexOf("경도");
                    int length = msg2.length();
                    String lat = msg2.substring(num,length);
                    int end = lat.indexOf(",");
                    lat = lat.substring(3,end);

                    int num2 =  msg2.indexOf("위도");
                    int length2 = msg2.length();
                    String lon = msg2.substring(num2,length2);
                    int end2 = lon.indexOf(",");
                    lon = lon.substring(3,end2);

                    int num3 =  msg2.indexOf("약국명");
                    int length3 = msg2.length();
                    String name = msg2.substring(num3,length3);
                    int end3 = name.indexOf(",");
                    name = name.substring(4,end3);

                    int num4 =  msg2.indexOf("주소");
                    int length4 = msg2.length();
                    String address = msg2.substring(num4,length4);
                    int end4 = address.indexOf(",");
                    address = address.substring(3,end4);



                    try{
                        double DoubleLon = Double.parseDouble(lon);
                        double DoubleLat = Double.parseDouble(lat);
                    }catch (NumberFormatException e){
                        continue;
                    }


                    //마커찍기---
                    double DoubleLon = Double.parseDouble(lon);
                    double DoubleLat = Double.parseDouble(lat);


                    if(DoubleLat > longitude- 0.05 && DoubleLat < longitude + 0.05 && DoubleLon > latitude- 0.05 && DoubleLon < latitude + 0.05) {
                        String distance = calcDistance(mCurrentLat, mCurrentLng, DoubleLon, DoubleLat);
                        tArray.add(name+" "+distance);
                        name_sort(tArray);


                        //adapter.add(name + " "+ distance);





                        MapPoint mapPoint = MapPoint.mapPointWithGeoCoord(Double.parseDouble(lon), Double.parseDouble(lat)); // 마커 찍을 위치 설정
                        MapPOIItem marker = new MapPOIItem();
                        marker.setItemName(name);
                        marker.setTag(0);
                        marker.setMapPoint(mapPoint);
                        marker.setMarkerType(MapPOIItem.MarkerType.BluePin); // 기본으로 제공하는 BluePin 마커 모양.
                        marker.setSelectedMarkerType(MapPOIItem.MarkerType.RedPin); // 마커를 클릭했을때, 기본으로 제공하는 RedPin 마커 모양.
                        mapView.addPOIItem(marker);
                    }

                }
            }
            @Override
            public void onCancelled(@NonNull DatabaseError databaseError) {

            }
        });

**Name Sort**

           private ArrayList<String> name_sort(ArrayList<String> input){

        for(int i=0; i<input.size()-1; i++){
            for(int j=0; j<input.size()-1;j++){
                String str1 = input.get(j);
                String newStr1 = str1.substring(str1.indexOf("국")+1);
                double tmp1 = Double.parseDouble(newStr1);


                String str2 = input.get(j+1);
                String newStr2 = str2.substring(str2.indexOf("국")+1);
                double tmp2 = Double.parseDouble(newStr2);

                if(tmp1>tmp2){
                    String temp = input.get(j);
                    input.add(j,str2);
                    input.remove(j+1);
                    input.add(j+1, str1);
                    input.remove(j+2);
                }
            }
        }
        return input;
    }