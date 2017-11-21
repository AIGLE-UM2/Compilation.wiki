1.	STRUCTURES DE DONNÉES
La première étape consiste à définir la structure de données VM et à implémenter son API :
•	make-vm : crée une machine virtuelle, avec un nom, une certaine taille de mémoire, etc. ;

;1_1 : make-vm : crée une machine virtuelle, avec un nom, une certaine taille de mémoire, etc. ;
;1_2 : get-register / set-register pour accéder au contenu des registres ;
;1_3 : get-memory / set-memory pour accéder au contenu de la mémoire à une adresse donnée.
;fonction de création de la vm
;nomVm: nom de la vm sur laquelle faire l'opération
;tailleMem: la taille de la memoire allouer a la vm

      (defun make-vm (nomVm tailleMem)
         (progn
      ;création des registres spéciaux
      (setf (get nomVm 'FP) 0) ;Frame Pointer
      (setf (get nomVm 'SP) 0) ;Stack Pointer
      (setf (get nomVm 'PC) 0) ;Program Counter

      ;création des registres de données
      (setf (get nomVm 'R0) 0)
      (setf (get nomVm 'R1) 0)
      (setf (get nomVm 'R2) 0)


      ;création des drapeaux

      ;création de la memoire
      (setf (get nomVm 'memoire) (make-array tailleMem :initial-element ()))           

    nomVm))
;https://www.tutorialspoint.com/lisp/lisp_arrays.htm