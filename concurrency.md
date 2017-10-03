# Concurrency

## Empfehlungen

* Kritische Abschnitte so kurz wie möglich halten
* Funktusaufrufe (sofern möglich) in kritischen Abschnitten vermeiden
* Codestruktur ggf. überarbeiten
* temporäre Variablen verwenden / keine Globalen Variablen verwenden

## Atomic Operations

Atomare Operationen sind Operationen die vom Prozessor ohne Unterbrechung ausgeführt werden.  
Sie können nicht auf beliebige Datentypen angewandt werden.  Zur Verfügung stehen:  
* Spezielle Integer
* auf Bits einer 32 Bit Variable

Einige Atomare Operationen:
* atomic_read()
* atomic_set()

* atomic_add()
* atomic_sub()

* atomic_inc()
* atomic_dec()

* atomic_sub_and_test()
* atomic_inc_and_test()
* atomic_dec_and_test()

...

## Semaphore

Mit einem Semaphore werden Codeabschnitte über einen Variablenwert abgesichert. Wenn er Wert z.B. >= 0 ist dann ist der Zutritt erlaubt ansonsten muss noch gewartet werden.  

Für Funktionen im Interrupt Kontext sind Semaphoren ungeignet (ISR, SoftIRQ, Timer, Tasklet)

## Mutex

Ein Mutex ist ein Semaphore der das verwenden von kritischen Abschnitten nur einem Thread zu selben Zeit erlaubt.

Das Makro `DEFINE_MUTEX ()` richtet ein Mutex ein.  
Alternativ kann auch eine Variable mit dem Typ `struct mutex` angelegt werden und mit `mutex_init()` initialisiert werden.  
`mutex_lock()` wird vor dem Betreten des kritischen Codeabschnittes verwendet und 
`mutex_unlock()` wird vor dem Verlassen des kritischen Abschnittes ausgeführt und gibt so den Mutex wieder frei.

## Kernel Thread API

`<linux/kthread.h>`

* `struct task_struct *kthread_create()` erzeugt einen Kernel Thread ohne ihn zu starten (aktivieren)
* `int wake_up_process()` aktivert einen Kernel Thread
* `struct task_struct *ktrhead_run()` Kombination aus `kthread_create()` und `wake_up_process()`
* `int kthread_stop()` beendet einen gestarteten, aber noch nicht aktivierten Thread

## Completion API

Damit mehrere Threads/Prozesse sich synchronisieren können gibt es Completion Objekte in Form eines `struct completion`.  
`DECLARE_COMPLETION()`richtet die Synchronisation ein.  

* complete()
* complete_and_exit()
* complete_all()

* wait_for_completion()
* wait_for_completion_timeout()
* wait_for_completion_interruptible()
* wait_for_completion_interruptible_timeout()

## Spinlocks
