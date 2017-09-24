# Device Driver Model (DDM)

Das DDM definiert eine einheitliche Sicht auf die Komponenten der I/O Architektur:
* Busse
* Schnittstellen
* Schnittstellen-Treiber

Die Abbildung der Komponenten erfolgt auf das sysfs Dateisystem (*/sys*).  

Die Zentralen Elemente des DDM sind die Kernel Objekte (*kobjects*), welche das DDM zusammen halten.  
Im Kernel wird das *kobject* für folgende Dinge verwendet:
* Reference Counting: Gibt an wie viele Code Abschnitte das *kobject* noch benutzen und ermöglicht das Lifecycle Tracking. Wenn keine Referenz mehr vorhanden ist wird das *kobject* nicht mehr gebraucht und kann gelöscht werden
* *sysfs* Repräsentation
* Data Structure Glue
* Hotplug event handling

Ein Kernel Objekt ist eine Abstrakte Rekursive Struktur welche dem Kernel ermöglicht andere Strukturen/Objekte einheitlich zu verarbeiten (reference counting), ohne die genaue Implementierung kennen zu müssen.  
Deswegen wird ein *kobject* in container Objekte eingebettet z.B. in das `struct` *cdev*. Da es in `C` keine Objekt Orientierte Vererbung gibt, kann *cdev* nicht von *kobject* erben sondern muss es als Attribut halten.


```c
// <linux/kobject.h>

struct kobject {
	const char		*name;
	struct list_head	entry;
	struct kobject		*parent;
	struct kset		*kset;
	struct kobj_type	*ktype;
	struct kernfs_node	*sd; /* sysfs directory entry */
	struct kref		kref;
	
	...

}
```

## Weitere Begrifflichkeiten

* **kset**: Menge von kobjects
* **subsystem**: Verkette kset Gruppen
* **kobj_type**: Repräsentation des Typ des Kernel Objekts

## sysfs

**sysfs** ist ein virtuelles Dateisystem welches die Hardware Resourcen auf */sys* hierarschich in abbildet und so dem User Space eine Schnittstelle bietet.  
Ein *kobject*, *kset*, oder *subsystem* ist im *sysfs* nur sichtbar wenn es beim Kernel registriert wurde.  

Im *sysfs* werden die einzelnen Elemente entweder als Verzeichnis oder Datei abgebildet:
* Verzeichnis: *subsystem*, *kset*, *kobject*
* Datei: *kobj_type*

Beispiel:

```bash
$ ls -l /sys/bus/pci/drivers/serial/

--w------- 1 root root 4096 Sep 24 16:20 bind
--w------- 1 root root 4096 Sep 24 16:20 new_id
--w------- 1 root root 4096 Sep 24 16:20 remove_id
--w------- 1 root root 4096 Sep 12 22:01 uevent
--w------- 1 root root 4096 Sep 24 16:20 unbind
```

* bus (subsystem)
  * pci (subsystem)
	* drivers (kset)
	  * serial (kobject)
		* attributes (kobj_type)
		
		

## Device Driver

* Block Device Driver: Ermöglichen wahlfreien Zugriff auf die Daten
* Character Device Driver: Ermöglicht nur einen sequentiellen Datenzugriff

Device Driver wurden vor Kernel Version 2.6 auf die die Major Number und die Minor Number abgebildet.  
* Major Number (8 Bit)
* Minor Number (8 Bit)

Ab Kernel 2.6 wird dieses Paar auf die 32 bit Device Number abgebildet.  
Das `struct` *dev_t* (<linux/types.h>) teilt die 32 bit in die Bereiche
* Major Number (12 bit)
* Minor Number (20 bit)
auf.  
Mit der Funktion


```c
// definition: <fs/char_dev.c>
// prototype:  <linux/fs.h>

int alloc_chrdev_region (	dev_t *  	dev,
	                        unsigned  	baseminor,
 	                        unsigned  	count,
 	                        const char *  	name);
```

kann die Major Number dynamisch vom Kernel zugewiesen werde.  
Es ist auch möglich diese statisch zu definieren, allerdings kann es dann zu Kollisionen kommen wenn diese Nummer schon von einem anderen Device verwendet wird.  
Die Werte die die Major Number annehmen kann, bewegen sich in den Räumen:
* 60-63
* 120-127
* 240-254


```bash
$ ls -l /dev | grep kmm

crw-------  1 root    root    250,   0 Sep 24 15:36 kmm
```


```
device_number = 262144000
major = 250
minor = 0
```

## Character Device 

Ein Character Device wird durch das `struct` *cdev* beschrieben.  

Im Kernel wird mit der Funktion *cdev_alloc()* Speicherplatz reserviert und mit *cdev_del()* wird dieser Speicher dann wieder freigegeben.


```c
// <linux/cdev.h>

struct cdev {
    struct kobject kobj;
    struct module *owner;
    struct file_operations *ops;
    struct list_head list;
    dev_t dev;
    unsigned int count;
};
```


## Zugriff Device Driver

Auf Device Driver wird aus dem Userspace über Dateien von `/dev` zugegriffen  
Aus User Space sicht wird auf einen Device Name zugegriffen.
Zum Beispiel: */dev/tty0*, */dev/sda0*, */dev/cdrom*

## Register Character Device

```c

#define KMM_DDVR_NAME "KernelModuleMonitor"
#define KMM_CLASS_NAME "KernelModuleMonitorClass"
#define KMM_DEVICE_NAME "kmm"

dev_t device_number;
struct cdev * cdev_struct = NULL;
struct class * class_struct = NULL;
struct device * device_struct = NULL;

result = alloc_chrdev_region(&device_number, 0, 1, "kmm");

MAJOR(device_number);
MINOR(device_number);

cdev_struct = cdev_alloc();

cdev_init(cdev_struct, device_number, &kmm_fops);

kobject_set_name($cdev_struct->kobj, KMM_DDVR_NAME);
cdev_struct->owner = THIS_MODULE;

result = cdev_add(cdev_struct, device_number, 1);

class_struct = class_create(THIS_MODULE, KMM_CLASS_NAME);

device_struct = device_create(class_struct, NULL, device_number, KMM_DEVICE_NAME);

```




## Structures

* dev_t
* cdev
* class
* device
* alloc_chrdev_region(&device_number, 0, 1, "kmm");
* MAJOR(device_number);
* MINOR(device_number);
* cdev_alloc();
* cdev_init(cdev_struct, $kmm_fops);



