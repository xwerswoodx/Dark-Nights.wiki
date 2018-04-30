Bildiğiniz üzere Native modülü üzerinde han ve şehirlerden asker kiralamamız mümkün. Daha doğrusu asker almamız mümkün demek daha doğru olur. Ancak bu başlığın asker kiralama olarak atılmasının sebebi ise, güncel sürümde düşünülen belli süreliğine asker kiralama olayından dolayıdır.

Daha önceki Dark Night sürümünde var olan bu özellikler bu sürümde biraz düşürülmüş ve daha dengeli bir hale getirilmiştir. Ayrıca yine köylerden ve hanlardan sizin namınıza ve ilişkinize göre daha fazla asker almanız mümkün olacaktır.

Köylerde bu durum iki adet değişkene bağlıdır.
* İlişki değişkeni:

*** a


1. Recruiting amount of volunteer troops from villages increases with renown and relationship.
  * module_scripts.py
  ** Replaced:
  *** script_update_volunteer_troops_in_village
  
2. Recruiting amount of troops from town tavern increases with renown.
  * module_scripts.py
  ** Replaced:
  *** script_update_mercenary_units_of_towns