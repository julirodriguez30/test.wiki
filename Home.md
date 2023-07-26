if  opción_1 == 1:
   print("tenis deportivos 120000")
   v_tenis = 120000

elif opción_1 == 2:
   print("tenis casuales 100000")
   v_tenis = 100000

else:
   print("opción invalida")

opción_2 = int (input("tipo de envio: \n 1.internacional \n 2.nacional \n elegir tipo: "))

if opción_2 == 1:
   print("internacional 60000")
   v_envio = 60000

elif opción_2 == 2:
   print("nacional 30000")
   v_envio = 30000

else:
   print("opción invalida")

print( v_tenis + v_envio)