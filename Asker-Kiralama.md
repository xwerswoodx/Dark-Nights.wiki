Bildiğiniz üzere Native modülü üzerinde han ve şehirlerden asker kiralamamız mümkün. Daha doğrusu asker almamız mümkün demek daha doğru olur. Ancak bu başlığın asker kiralama olarak atılmasının sebebi ise, güncel sürümde düşünülen belli süreliğine asker kiralama olayından dolayıdır.

Daha önceki Dark Night sürümünde var olan bu özellikler bu sürümde biraz düşürülmüş ve daha dengeli bir hale getirilmiştir. Ayrıca yine köylerden ve hanlardan sizin namınıza ve ilişkinize göre daha fazla asker almanız mümkün olacaktır.

** # Köyden asker alma sisteminde yapılan değişiklikler aşağıda belirtilmiştir;**
***
* **Değişiklikler:**
* **İlişki değişkeni:**
  İlişki değişkeni köyler için en önemli değişkenlerden biridir. Öyle ki köy ile ilişkiniz sıfır (0) altındaysa Kalradya'ya nam salmış bir kral olsanız bile köyden hiç kimse size katılmaya gönüllü olmaz. Bu yüzden hem Kalradya'ya nam salan hem de halkına iyi davranan bir kral(içe) veya lord(leydi) olmaya bakın. Tabi ki bu olumsuzluğun yanında, eğer köy ile ilişkiniz iyi ise, bu durumda da daha fazla insan size katılmaya gönüllü olacaktır. Ayrıca köy ile olan her +10 ilişki için de size katılmaya gönüllü olacak askerler daha iyi olacaklardır. Yani örnek vermem gerekir ise, ilişkinizin sıfır olduğu bir köyde çiftçi alırken, ilişkinizin on olduğu bir Svadya köyünden direkt olarak Svadyalı asker alabileceksiniz. Şuan yapılmamış olsa dahi, ilerleyen dönemde bu gönüllülerden istediğiniz kadarını almanızda ayarlanacak.

* **Nam Değişkeni:**

1. Recruiting amount of volunteer troops from villages increases with renown and relationship.
  * module_scripts.py
  ** Replaced:
  *** script_update_volunteer_troops_in_village
  
2. Recruiting amount of troops from town tavern increases with renown.
  * module_scripts.py
  ** Replaced:
  *** script_update_mercenary_units_of_towns