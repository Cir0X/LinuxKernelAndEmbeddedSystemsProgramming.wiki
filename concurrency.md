# Concurrency
 
## Zeitsteuerung

* Der Ablauf des Kernels wird über Timer Interrupts gesteuert
* Interrupts werden in regelmäßigen Abständen durch die Systemhardware erzeugt
* `HZ` Variable (<linux/param.h>) definiert abhängig vom System die Anzahl der Interrupts pro Sekunde (typischerweise: 100 bis 1000). Granularität: 1-10ms
* Bei jedem Timer Interrupt wird die `jiffie` Variable um eins erhöht

```
T = jiffies + n * HZ
```

Im Kernel greifen 2 Konzepte zur verzögerten Task Bearbeitung
* Tasklets
* Workqueues

## Workqueues vs Tasklets

* Tasklets sind atomar und müssen am "Stück" abgearbeitet werden ohne unterbrochen zu werden
* Workqueues können unterbrochen werden und "schlafen" gelegt werden
* Workqueues werden als Kernel Thread realisiert. Funktionen werden zum abarbeiten in die Queue eingefügt und wenn diese leer ist wird der Thread schlaffen gelegt
* Tasklets werden bevorzugt ausgeführt und haben so eine geringere Latenz
* Workqueues sind nicht atomar und haben eine höhere Latenz. Das heißt sie werden potentiell später/seltener ausgeführt als Tasklets

```c

// Einrichten der workqueue
create_workqueue() // Pro Prozessor(kern) wird eine Workqueue gestartet
create_singlethread_workqueue()

// Initialisierung von Work für die WQ per Präprozessor Makro
DECLARE_WORK()
DECLARE_DELAYED_WORK()

// ... und zur Laufzeit
INIT_WORK()
INIT_DELAYED_WORK()

// Aufgabe einfügen
queue_work()
queue_delayed_work()

// Einträge in WQ löschen. != 0: Auftrag gelöscht; == 0: Es ist noch ein Auftrag in bearbeitung
cancel_delayed_work()

// Wird aufgerufen wenn cancel_delayed_work() einen Wert von 0 zurückgibt wird der Task aus dem System entfernt
flush_workqueue()

// Entfernen der WQ
destroy_workqueue()

```


# Absicherung von Kritschen Abschnitten

## Definition

Kritische Abschnitte können durch mehrere Prozesse/Threads die um den Zugriff auf ein Betriebsmittel konkurrieren (Hardware, Datenstrukturen). Dies wird auch Race Conditions genannt.

Kritische Abschnitte erfolgen bspw. durch:
* Atomare Operationen
* Semaphore (Mutex)
* Spinlocks
* Interrupt Sperren

Mechanismen zum Schutz Kritischer Abschnitte müssen so implementiert werden, dass keine Deadlocks entstehen, da das System ansonsten zum stehen kommt.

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

Spinlocks schützen kritische Abschnittle in allen Kontexten, auch dort wo warten nicht erlaubt ist z.B.: Interrupt Kontext.  
Wenn ein Prozess/Thread wartet das ein anderer Prozess/Thread den kritischen Abschnitt verlässt, wird der Zustand des ersteren als Spinning bezeichnet.

Spinlocks ermöglichen eine einheitliche Schnittstelle für Ein- und Mehrprozessorsysteme. So ist es nicht nötig extra für Einprozessorsysteme eine Implementierung mit Sempahores/Mutexes vor zu nehemen.

* Einprozessormaschine => Interruptsperre
* Mehrprozessormaschine => Spinlocks

Es gibt 3 Typen von Spinlocks:
* Interrupt und "normale" Spinlocks
* Lese/Schreib Spinlocks
* Sequencelocks

Spinlocks warten aktiv im unteschied zu Semaphoren/Mutex. Semaphore werden unterbrochen und es wird ihnen die Rechenzeit entzogen. Passiert das häufig, häuft sich ein gewisser Overhead an der zu langsameren Ausführung führt. Durch das aktive warten von Spinlocks werden seltener Kontextwechsel vollzogen, jedoch wird auch mehr Prozessorzeit durch das aktive warten verbraucht.  
Spinlocks lohnen sich dann, wenn mehr oder gleich viele Prozessor(kerne) zur Verfügung stehen als es konkurrierende Prozesse/Threads gibt.  
Gibt es mehr Threads als Prozessorkerne werden wieder Kontextwechsel vollzogen und es ensteht wieder Overhead, sodass sich die zusätzliche Prozessorzeit des aktiven wartens nicht mehr lohnt.


| Verfahren | Vorteil | Nachteil |
|    :-:    |   :-:   |    :-:   |
| Semaphore/Mutext | Thread kann suspended werden | Overhead durch Kontextwechsel |
| Spinlock  | Keine Kontextwechsel | Auf dem Thread wird aktiv gewartet (spinning) |


### Anwendung von Spinlocks

```c
#include <linux/asm(-generic)/spinlock.h>

// Definition eines Spinlock Objekts per Makro
static DEFINE_SPINLOCK(<NAME>) // ab Kernel Version 2.6.39 verfügbar

// Alternative Initialiserugn des Spinlock Objekts
spin_lock_init()


spin_lock_irqsave(spinlock_t *, unsigned long)

spin_lock_irqrestore()

// Sperrt SoftIRQs (Software Interrupts) (Timer, Tasklets) aber keine Hardware IRQs (Interrupts)
spin_lock_bh()

spin_unlock_bh()

// "Normaler" Spinlock.
// Falls ein Thread im Besitz des Locks ist würde die ISR (Interrupt Service Routine) aktiv
// und auf Freigabe des anderen Threads "warten" (spinning).
// ISR ist nicht unterbrechbar
spin_lock()

spin_unlock()
```
