Bildiğiniz üzere Native modülü üzerinde han ve şehirlerden asker kiralamamız mümkün. Daha doğrusu asker almamız mümkün demek daha doğru olur. Ancak bu başlığın asker kiralama olarak atılmasının sebebi ise, güncel sürümde düşünülen belli süreliğine asker kiralama olayından dolayıdır.

Daha önceki Dark Night sürümünde var olan bu özellikler bu sürümde biraz düşürülmüş ve daha dengeli bir hale getirilmiştir. Ayrıca yine köylerden ve hanlardan sizin namınıza ve ilişkinize göre daha fazla asker almanız mümkün olacaktır.

***
**Köyden asker alma sisteminde yapılan değişiklikler;**
* _**İlişki değişkeni:**_
  İlişki değişkeni köyler için en önemli değişkenlerden biridir. Öyle ki köy ile ilişkiniz sıfır (0) altındaysa Kalradya'ya nam salmış bir kral olsanız bile taban ve ilişki değişkenlerinden yararlanamayacaksınız. Yine de namınız sayesinde size katılmak isteyen askerler olacaktır, ancak eğer yüksek bir nama sahip değilseniz bu asker sayısı bir elin beş parmağını bile geçmeyebilir. Bu yüzden hem Kalradya'ya nam salan hem de halkına iyi davranan bir kral(içe) veya lord(leydi) olmaya bakın. Tabi ki bu olumsuzluğun yanında, eğer köy ile ilişkiniz iyi ise, bu durumda da daha fazla insan size katılmaya gönüllü olacaktır. Ayrıca köy ile olan her +10 ilişki için de size katılmaya gönüllü olacak askerler daha iyi olacaklardır. Yani örnek vermem gerekir ise, ilişkinizin sıfır olduğu bir köyde çiftçi alırken, ilişkinizin on olduğu bir Svadya köyünden direkt olarak Svadyalı asker alabileceksiniz. Tabi ki bu her zaman geçerli değildir, tamamiyle şans orantılıdır. Yani ne kadar yüksek ilişkiniz var ise şansınız o kadar artacaktır.

* _**Nam değişkeni:**_
  Nam değişkeni ilişki kadar etkin olmasa da özellikler oyun ilerlediğinde en önemli etken olacaktır. Çünkü ilişki 100 olduğunda dahi +10 dan fazla etki göstermezken, Namda böyle bir limitleme yoktur. Her 100 nam başına +1 fazladan asker size gönüllü olacaktır. Buda 1000 namda +10, 10000 namda +100 asker demek oluyor. Yani oyun ilerlediği zaman, köylerden alacağınız askerler ile ordu kurmanız mümkün olacak.

* _**Nüfus değişkeni:**_
  Şuan aktif değildir. Ancak düşünülen sistemlerden birisidir, nüfus değişkeni ise azami olarak alınabilecek asker sayısını belirleyecektir. Bunun nedeni ise 100 kişilik köyden 100+ asker alınması saçma olacağındandır. Ancak şuan aktif değildir, yapılıp yapılmayacağı kesin olmamakla beraber, düşünülen bir değişken olduğundan buraya not düşmek istedim.

* _**Değişkenlerin etkisi:**_
  Değişkenlerin asker sayısına etkisi **[(İlişki / 10) + (Nam / 100) + taban] / asker seviyesi** şeklindedir. Taban asker sayısı 0 ile 10 arasında rastgele dönmektedir. Asker seviyesi ise asgari ve azami değerleri değiştirmektedir. Asker seviyesi ne kadar yüksek ise gönüllü sayısı aynı oranda azalmaktadır. Tabi ki ilerleyen oyunda iyi bir nam ve ilişki ile bu azalmanın önüne geçilebilmektedir.

* _**İstenilen miktarda asker alma:**_
  Şuan yapılmamış olsa da köy ve şehirlerden istediğiniz kadar asker alabileceğiniz bir sistem getirilecek.

* _**Köyden zorla asker alma:**_
  Köyden zorla asker almak yine mümkün olan özelliklerden birisidir. Gönüllü toplamanın aksine bu özellik köy menüsünde bulunan "Saldırgan bir eylemde bulun" menüsü altındadır. Yani saldırgan bir eylemde bulunup gönüllü olan askerlerden daha fazla asker almanız, hatta ilişkiniz sıfır altında olsa bile, yine de 3 ile 9 asker arasında asker alabileceksiniz, yada çok yüksek nama sahip birisi iseniz 100 asker yerine zorla 200 hatta 300 köylünün ordunuza katılmasını sağlayabilirsiniz. Ancak bunu yaptığınız takdirde köy ile olan ilişkinizin zayıflayacağını unutmayın.
***
* _**Yeni eklenen paralı askerler:**_
  Şuanda çok fazla olmasalar da (güzel isim bulursam çoğaltacağım) bunu da belirtmekte gerek gördüm. Yeni eklenen paralı askerler 5 adettir. Bunlardan birisi hanlardan da alabileceğiniz Bounty Hunter (Ödül Avcısı) ve diğer 4 tanesi ise sadece belli birimleri geliştirerek ulaşabileceğiniz, Çöl Süvarileri, Kara Şövalyeler, Kara Avcılar ve Kara Kargıcılardır.


1. Recruiting amount of volunteer troops from villages increases with renown and relationship.
  * module_scripts.py
  ** Replaced:
  *** script_update_volunteer_troops_in_village
  
2. Recruiting amount of troops from town tavern increases with renown.
  * module_scripts.py
  ** Replaced:
  *** script_update_mercenary_units_of_towns