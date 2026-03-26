# Jak programować ruch człowieka?

### Współrzędne vs obroty

Animacja 3D i robotyka korzystają w 99% przypadków z kątów i obrotów do modelowania ruchu, zamiast współrzędnych 3D. Powodów jest 1000. Polecam przyjrzenie się co się dzieje z naszymi stawami jak uniesiemy dłoń do góry. Nie jedziemy nią jak po szynie po jednej osi, tylko 3 stawy obracają się jednocześnie na różne sposoby. Łatwiej mierzyć te kąty, niż odmierzać linijką od ziemii i ścian jaka jest pozycja bezwględna każdego stawu. 

### Kinematyka

Mediapipe Pose wykorzystywany w projekcie estymuje współrzędne 3D na podstawie obrazu. To niedobrze (patrz wyżej). Ja chcę obroty! Więc będę robić matematyczne rzeczy, które przekształcą te punkty w wektory, później macierze i na koniec kwaterniony. Te matematyczne rzeczy wchodzą w obszar kinematyki prostej i odwrotnej. Wykorzystywana jest zarówno w programach takich jak Blender, jak i w robotyce przemysłowej. 

Brzmi enigmatycznie? Sięgnij po wyjaśnienia:
- kinematyka (według ludzi od animacji): https://www.youtube.com/watch?v=c1iv0dbtMJ4
- kinematyka (według ludzi od robotyki):
   - macierze i układy współrzędnych https://www.youtube.com/watch?v=FvgGSgvB2I0
   - kinematyka prosta https://www.youtube.com/watch?v=_8T7RjXL07M
   - kinematyka odwrotna https://www.youtube.com/watch?v=8D0sO8mymQ8

### Kwaterniony

W sekcji wyżej padło magiczne słowo kwaternion. Skoro liczymy obroty, to czemu nie chcemy korzystać z kątów? 
To bardzo nieefektywne. Dodatkowo, [kąty Eulera](https://en.wikipedia.org/wiki/Euler_angles) narażone są na [blokadę gimbala](https://en.wikipedia.org/wiki/Gimbal_lock) i wprowadzają niejednoznaczność (jedna pozycja może być przedstawiona na kilka sposobów). Tworzą też problemy przy interpolacji, gdzie przejście z 350° do 10° będzie skutkować wyborem dłuższej ścieżki.

Kwaterniony rozwiązują te problemy! Są jednak o wiele mniej intuicyjne...

Można się podjąć zrozumienia ich magii tutaj: https://www.youtube.com/watch?v=d4EgbgTm0Bg&t=207s

Przetestuj kwaterniony i kąty Eulera na własnej skórze na https://quaternions.online.