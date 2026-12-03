# Vehicle Service Centre Management System

## 1. Project Title and Problem Statement
**Project Title:** Vehicle Service Centre Management System  

**Problem Statement:**  
Traditional vehicle service centres often rely on manual registers or disconnected spreadsheets to track customer records, vehicle registrations, job cards, service progress, and billing. This leads to duplicate entries, calculation mistakes in labour and spare parts billing, difficulty tracking pending vs. completed jobs, and data loss when sessions end.  

This project solves that problem by providing a modular, menu-driven **Vehicle Service Centre Management System** written in C. It validates customer and vehicle data, manages service requests across workflow stages (`Pending`, `In Progress`, `Completed`), automatically calculates bills with 18% GST, generates customer-wise and service-wise reports alongside a live operational dashboard, and persists all records across runs using flat text files.

---

## 2. Team Details
* **Team Name:** Team Adil & Hardik
* **Batch No.:** Batch – 16 (B.Tech CSE, UPES)
* **Team Members:**
  * **Adil** — System Architecture, Header Design (`service.h`), Main Menu & Input Validation (`main.c`), Customer & Vehicle Module (`customer.c`), Service Workflow (`service.c`)
  * **Hardik** — Automatic GST Billing (`billing.c`), Analytical Reports (`reports.c`), Service Dashboard (`dashboard.c`), File Persistence & Export (`file_handler.c`)

---

## 3. Objectives and Features
### Objectives
* Build a clean, multi-file modular C application with clear separation of concerns across `.h` and `.c` source modules.
* Enforce strict input validation on IDs, 10-digit phone numbers, uppercase unique vehicle registration numbers, calendar dates, and minimum service charges.
* Automate billing calculations with GST and provide real-time operational summaries and persistent storage.

### Key Features
1. **Customer & Vehicle Management:** Register unique customers with validated 10-digit phone numbers and link unique vehicle registration numbers (auto-converted to uppercase).
2. **Service Request Lifecycle:** Create service requests only for registered customers with vehicles, validate dates (including leap years), and track status across `Pending`, `In Progress`, and `Completed`.
3. **Job Modification Guardrails:** Modify active (`Pending` / `In Progress`) jobs while locking `Completed` jobs from unauthorized edits.
4. **Automatic 18% GST Billing:** Computes subtotal (`Labour + Parts`), 18% GST, and itemized final bills.
5. **Reports & Live Dashboard:** Displays customer-wise billing totals, service-type breakdowns, pending/completed lists, exported `service_report.txt`, and a real-time dashboard of customers, vehicles, job counts, and revenue.
6. **File Persistence:** Automatically loads existing records at startup and saves changes to `customers.txt` and `services.txt`.

---

## 4. Algorithm / Pseudocode & Execution Flow

### Execution Flowchart
```text
[START]
   │
   ▼
[Load customers.txt & services.txt into dynamic arrays]
   │
   ▼
[Display 12-Option Main Menu] ◄───────────────────────┐
   │                                                  │
   ▼                                                  │
[Read & Validate User Choice (1–12)]                  │
   │                                                  │
   ├──► 1, 2, 5 : Add / Search Customer & Vehicle ────┤
   ├──► 3, 4, 6, 7 : Create / View / Update Service ──┤
   ├──► 8 : Calculate & Print Itemized GST Bill ──────┤
   ├──► 9, 10 : Generate Reports / Export / Dashboard ┤
   ├──► 11 : Manual Save or Reload Files ─────────────┤
   │                                                  │
   └──► 12 : [Save Data to Files] ─► [Free Memory] ─► [EXIT]
```

### Pseudocode
```text
BEGIN
    CALL loadData() to populate customers[] and services[] from text files
    DO
        DISPLAY menu options 1 to 12
        READ integer choice
        SWITCH (choice)
            CASE 1: CALL addCustomer()
            CASE 2: CALL addVehicle()
            CASE 3: CALL createService()
            CASE 4: CALL displayServices()
            CASE 5: CALL searchCustomer()
            CASE 6: CALL updateStatus()
            CASE 7: CALL modifyService()
            CASE 8: CALL showBill()
            CASE 9: CALL reports()
            CASE 10: CALL dashboard()
            CASE 11: Save or reload files based on user selection
            CASE 12: CALL saveData()
            DEFAULT: DISPLAY "Invalid menu option."
        END SWITCH
    WHILE (choice != 12)
    FREE dynamically allocated customers and services arrays
END
```

---

## 5. C Programming Concepts Used
* **Structures & Nested Structures (`struct`):** `Vehicle` nested inside `Customer`, and `Date` nested inside `ServiceRecord`.
* **Enumerations (`enum`):** `ServiceStatus` (`PENDING`, `IN_PROGRESS`, `COMPLETED`) for clean state tracking.
* **Dynamic Memory Allocation:** `realloc()` and `free()` for growing customer and service arrays dynamically without fixed limits.
* **Pointers & Modular Multi-File Architecture:** Shared declarations via `service.h`, global linkages with `extern`, constants via `const`, and internal helpers with `static`.
* **String Processing & Input Sanitization:** Safe line input with `fgets()`, `sscanf()`, `strcspn()`, `strstr()`, `toupper()`, and `isdigit()`.
* **File Handling:** Structured pipe-delimited persistence (`fopen()`, `fprintf()`, `fgets()`, `sscanf()`, `fclose()`) for `customers.txt`, `services.txt`, and `service_report.txt`.

---

## 6. Instructions to Compile and Execute (Kali Linux)

### Directory Layout
```text
Capstone project using C/
├── README.md
├── teamname.pdf
├── teamname.pptx
├── screenshots/
└── src/
    ├── service.h
    ├── main.c
    ├── customer.c
    ├── service.c
    ├── billing.c
    ├── reports.c
    ├── dashboard.c
    └── file_handler.c
```

### Compile and Run Commands
```bash
gcc -Wall -Wextra src/*.c -o vsc_app
./vsc_app
```

---

## 7. Sample Test Cases

| Test Case | Module / Feature | Sample Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Customer & Vehicle Registration | Menu `1` -> ID: `1`, Name: `Amit`, Contact: `9876543210`, Add vehicle: `1`, Reg: `uk07ab1234`, Type: `Car`, Model: `Swift` | Customer saved; registration normalized to `UK07AB1234` and linked to ID `1` | `Customer added.` and `Vehicle saved.` with `UK07AB1234` | Pass |
| **TC-02** | Duplicate / Validation Check | Menu `1` -> ID: `1` (or 8-digit contact `12345678`) | Rejects duplicate ID or invalid phone number | `Invalid or duplicate customer ID.` / `Contact must have 10 digits.` | Pass |
| **TC-03** | Service Creation & 18% GST Billing | Menu `3` -> Service ID: `10`, Cust ID: `1`, Date: `03 12 2026`, Type: `Oil Change`, Parts: `Engine Oil`, Labour: `500`, Parts: `1200` | Calculates `(500 + 1200) * 1.18 = Rs 2006.00` (GST `Rs 306.00`) | `Service created. Total Rs 2006.00` and itemized bill shows `TOTAL: Rs 2006.00` | Pass |
| **TC-04** | Status Update & Edit Lock | Menu `6` -> Service ID: `10`, Status: `2` (`Completed`), then Menu `7` -> Service ID: `10` | Updates status to `Completed` and blocks further modification | `Status updated.` followed by `Completed jobs cannot be modified.` | Pass |
| **TC-05** | Dashboard & File Persistence | Menu `10` (Dashboard), Menu `12` (Exit), then restart `./vsc_app` | Displays revenue `Rs 2006.00`, saves files on exit, and reloads `1 customers and 1 services` on restart | `Records saved.` on exit and `Loaded 1 customers and 1 services.` on restart | Pass |
```

```markdown:Combined Code for PDF Export:teamname.md
# Vehicle Service Centre Management System
**Course:** C Programming Capstone Project (HDOC Day-95)  
**Batch:** Batch – 16 | **Team:** Adil & Hardik  

---

## 1. `service.h`
```c
#ifndef SERVICE_H
#define SERVICE_H

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

typedef struct {
    char number[20], type[20], model[30];
} Vehicle;

typedef struct {
    int customerId, hasVehicle;
    char name[50], contact[20];
    Vehicle vehicle;
} Customer;

typedef struct {
    int day, month, year;
} Date;

typedef enum {
    PENDING,
    IN_PROGRESS,
    COMPLETED
} ServiceStatus;

typedef struct {
    int serviceId, customerId;
    Date date;
    char type[40], parts[100];
    float labour, partsCost, total;
    ServiceStatus status;
} ServiceRecord;

extern const float GST_RATE, MIN_LABOUR_CHARGE;
extern Customer *customers;
extern ServiceRecord *services;
extern int nc, ns;

void readString(const char *prompt, char *out, int size);
int readInt(const char *prompt);
float readFloat(const char *prompt);
int findCustomer(int id);
int findService(int id);
void addCustomer(void);
void addVehicle(void);
void searchCustomer(void);
void createService(void);
void displayServices(void);
void updateStatus(void);
void modifyService(void);
float calculateServiceCost(const ServiceRecord *s);
void showBill(void);
void reports(void);
void dashboard(void);
void saveData(void);
void loadData(void);
void exportReport(void);

#endif
```

---

## 2. `main.c`
```c
#include "service.h"

Customer *customers = NULL;
ServiceRecord *services = NULL;
int nc = 0, ns = 0;

void readString(const char *prompt, char *out, int size) {
    printf("%s", prompt);
    if (!fgets(out, size, stdin)) {
        out[0] = 0;
        return;
    }
    if (!strchr(out, '\n')) {
        int c;
        while ((c = getchar()) != '\n' && c != EOF);
    }
    out[strcspn(out, "\n")] = 0;
    for (int i = 0; out[i]; i++) {
        if (out[i] == '|') out[i] = '/';
    }
}

int readInt(const char *prompt) {
    char b[80], tail;
    int n;
    for (;;) {
        readString(prompt, b, sizeof b);
        if (sscanf(b, " %d %c", &n, &tail) == 1) return n;
        puts("Enter a valid integer.");
    }
}

float readFloat(const char *prompt) {
    char b[80], tail;
    float n;
    for (;;) {
        readString(prompt, b, sizeof b);
        if (sscanf(b, " %f %c", &n, &tail) == 1 && n == n && n < 1e9f && n > -1e9f)
            return n;
        puts("Enter a valid amount.");
    }
}

int main(void) {
    int c;
    loadData();
    do {
        puts("\n=== VEHICLE SERVICE CENTRE ===");
        puts("1. Add customer");
        puts("2. Add vehicle");
        puts("3. Create service request");
        puts("4. Display services");
        puts("5. Search customer/vehicle");
        puts("6. Update status");
        puts("7. Modify service");
        puts("8. Calculate cost / bill");
        puts("9. Reports");
        puts("10. Dashboard");
        puts("11. Save / Reload");
        puts("12. Exit");

        c = readInt("Choice: ");
        switch (c) {
            case 1: addCustomer(); break;
            case 2: addVehicle(); break;
            case 3: createService(); break;
            case 4: displayServices(); break;
            case 5: searchCustomer(); break;
            case 6: updateStatus(); break;
            case 7: modifyService(); break;
            case 8: showBill(); break;
            case 9: reports(); break;
            case 10: dashboard(); break;
            case 11:
                if (readInt("1.Save 2.Reload: ") == 1) saveData();
                else loadData();
                break;
            case 12: saveData(); break;
            default: puts("Invalid menu option.");
        }
    } while (c != 12);

    free(customers);
    free(services);
    return 0;
}
```

---

## 3. `customer.c`
```c
#include "service.h"

int findCustomer(int id) {
    for (int i = 0; i < nc; i++) {
        if (customers[i].customerId == id) return i;
    }
    return -1;
}

static int duplicateVehicle(const char *number, int except) {
    for (int i = 0; i < nc; i++) {
        if (i != except && customers[i].hasVehicle &&
            !strcmp(customers[i].vehicle.number, number)) {
            return 1;
        }
    }
    return 0;
}

void addVehicle(void) {
    int i = findCustomer(readInt("Customer ID: "));
    if (i < 0) {
        puts("Customer not found.");
        return;
    }

    Vehicle v;
    readString("Registration number: ", v.number, sizeof v.number);
    for (int j = 0; v.number[j]; j++) {
        v.number[j] = (char)toupper((unsigned char)v.number[j]);
    }
    if (!v.number[0] || duplicateVehicle(v.number, i)) {
        puts("Invalid or duplicate registration.");
        return;
    }

    readString("Vehicle type: ", v.type, sizeof v.type);
    readString("Model: ", v.model, sizeof v.model);
    if (!v.type[0] || !v.model[0]) {
        puts("Vehicle details cannot be empty.");
        return;
    }

    customers[i].vehicle = v;
    customers[i].hasVehicle = 1;
    puts("Vehicle saved.");
}

void addCustomer(void) {
    Customer c = {0};
    strcpy(c.vehicle.number, "");
    strcpy(c.vehicle.type, "-");
    strcpy(c.vehicle.model, "-");

    c.customerId = readInt("Customer ID: ");
    if (c.customerId <= 0 || findCustomer(c.customerId) >= 0) {
        puts("Invalid or duplicate customer ID.");
        return;
    }

    readString("Customer name: ", c.name, sizeof c.name);
    if (!c.name[0]) {
        puts("Name required.");
        return;
    }

    readString("10-digit contact: ", c.contact, sizeof c.contact);
    if (strlen(c.contact) != 10) {
        puts("Contact must have 10 digits.");
        return;
    }
    for (int j = 0; j < 10; j++) {
        if (!isdigit((unsigned char)c.contact[j])) {
            puts("Digits only.");
            return;
        }
    }

    Customer *p = realloc(customers, (nc + 1) * sizeof *customers);
    if (!p) {
        puts("Out of memory.");
        return;
    }
    customers = p;
    customers[nc++] = c;
    puts("Customer added.");

    if (readInt("Add vehicle now? 1.Yes 0.No: ") == 1) {
        addVehicle();
    }
}

void searchCustomer(void) {
    char q[60], id[30];
    int found = 0;
    readString("Customer ID, name or vehicle number: ", q, sizeof q);
    for (int j = 0; q[j]; j++) {
        q[j] = (char)toupper((unsigned char)q[j]);
    }

    for (int i = 0; i < nc; i++) {
        char name[50], number[20];
        snprintf(id, sizeof id, "%d", customers[i].customerId);
        snprintf(name, sizeof name, "%s", customers[i].name);
        snprintf(number, sizeof number, "%s", customers[i].vehicle.number);
        for (int j = 0; name[j]; j++) {
            name[j] = (char)toupper((unsigned char)name[j]);
        }

        if (!strcmp(id, q) || strstr(name, q) ||
            (customers[i].hasVehicle && strstr(number, q))) {
            printf("ID:%d Name:%s Contact:%s Vehicle:%s Model:%s\n",
                   customers[i].customerId, customers[i].name, customers[i].contact,
                   customers[i].hasVehicle ? customers[i].vehicle.number : "None",
                   customers[i].hasVehicle ? customers[i].vehicle.model : "-");
            found = 1;
        }
    }
    if (!found) puts("No matching customer.");
}
```

---

## 4. `service.c`
```c
#include "service.h"

int findService(int id) {
    for (int i = 0; i < ns; i++) {
        if (services[i].serviceId == id) return i;
    }
    return -1;
}

static int validDate(Date d) {
    if (d.year < 2000 || d.year > 2100 || d.month < 1 || d.month > 12 || d.day < 1)
        return 0;
    int days[] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    if (d.month == 2 && d.year % 4 == 0 && (d.year % 100 != 0 || d.year % 400 == 0))
        days[2] = 29;
    return d.day <= days[d.month];
}

static int readCosts(ServiceRecord *s) {
    s->labour = readFloat("Labour charge (min Rs 100): ");
    s->partsCost = readFloat("Parts cost: ");
    if (s->labour < MIN_LABOUR_CHARGE || s->partsCost < 0) {
        puts("Invalid costs.");
        return 0;
    }
    s->total = calculateServiceCost(s);
    return 1;
}

void createService(void) {
    static int sessionCount = 0;
    ServiceRecord s = {0};

    s.serviceId = readInt("Service ID: ");
    if (s.serviceId <= 0 || findService(s.serviceId) >= 0) {
        puts("Invalid or duplicate service ID.");
        return;
    }

    s.customerId = readInt("Customer ID: ");
    int ci = findCustomer(s.customerId);
    if (ci < 0 || !customers[ci].hasVehicle) {
        puts("Customer missing or no registered vehicle.");
        return;
    }

    s.date.day = readInt("Day: ");
    s.date.month = readInt("Month: ");
    s.date.year = readInt("Year: ");
    if (!validDate(s.date)) {
        puts("Invalid date.");
        return;
    }

    readString("Service type: ", s.type, sizeof s.type);
    readString("Parts/materials: ", s.parts, sizeof s.parts);
    if (!s.parts[0]) strcpy(s.parts, "None");
    if (!s.type[0] || !readCosts(&s)) return;

    ServiceRecord *p = realloc(services, (ns + 1) * sizeof *services);
    if (!p) {
        puts("Out of memory.");
        return;
    }
    services = p;
    services[ns++] = s;
    printf("Service created. Total Rs %.2f (session %d)\n", s.total, ++sessionCount);
}

void displayServices(void) {
    if (!ns) {
        puts("No services.");
        return;
    }
    for (int i = 0; i < ns; i++) {
        ServiceRecord *s = &services[i];
        int ci = findCustomer(s->customerId);
        printf("ID:%d Customer:%s Vehicle:%s Date:%02d-%02d-%04d Type:%s Parts:%s Total:Rs %.2f Status:%s\n",
               s->serviceId,
               ci >= 0 ? customers[ci].name : "Unknown",
               ci >= 0 ? customers[ci].vehicle.number : "-",
               s->date.day, s->date.month, s->date.year,
               s->type, s->parts, s->total,
               s->status == PENDING ? "Pending" :
               s->status == IN_PROGRESS ? "In Progress" : "Completed");
    }
}

void updateStatus(void) {
    int i = findService(readInt("Service ID: "));
    if (i < 0) {
        puts("Not found.");
        return;
    }
    int status = readInt("0.Pending 1.In Progress 2.Completed: ");
    if (status < 0 || status > 2) {
        puts("Invalid status.");
        return;
    }
    services[i].status = (ServiceStatus)status;
    puts("Status updated.");
}

void modifyService(void) {
    int i = findService(readInt("Service ID: "));
    if (i < 0) {
        puts("Not found.");
        return;
    }
    if (services[i].status == COMPLETED) {
        puts("Completed jobs cannot be modified.");
        return;
    }

    ServiceRecord s = services[i];
    readString("New service type: ", s.type, sizeof s.type);
    readString("New parts/materials: ", s.parts, sizeof s.parts);
    if (!s.type[0] || !readCosts(&s)) return;

    services[i] = s;
    puts("Service updated.");
}
```

---

## 5. `billing.c`
```c
#include "service.h"

const float GST_RATE = 0.18f, MIN_LABOUR_CHARGE = 100.0f;

float calculateServiceCost(const ServiceRecord *s) {
    return (s->labour + s->partsCost) * (1.0f + GST_RATE);
}

void showBill(void) {
    int i = findService(readInt("Service ID: "));
    if (i < 0) {
        puts("Not found.");
        return;
    }
    const ServiceRecord *s = &services[i];
    float subtotal = s->labour + s->partsCost;
    printf("\n--- SERVICE BILL #%d ---\nLabour: Rs %.2f\nParts: Rs %.2f\nSubtotal: Rs %.2f\nGST (18%%): Rs %.2f\nTOTAL: Rs %.2f\n",
           s->serviceId, s->labour, s->partsCost, subtotal, subtotal * GST_RATE, s->total);
}
```

---

## 6. `reports.c`
```c
#include "service.h"

void reports(void) {
    int ch = readInt("1.Customer-wise 2.Service-wise 3.Pending/In Progress 4.Completed 5.Export: ");
    if (ch == 5) {
        exportReport();
        return;
    }

    if (ch == 1) {
        for (int i = 0; i < nc; i++) {
            float sum = 0;
            int count = 0;
            for (int j = 0; j < ns; j++) {
                if (services[j].customerId == customers[i].customerId) {
                    sum += services[j].total;
                    count++;
                }
            }
            printf("%s (%s): %d services, Rs %.2f billed\n",
                   customers[i].name,
                   customers[i].hasVehicle ? customers[i].vehicle.number : "No vehicle",
                   count, sum);
        }
        return;
    }

    if (ch == 2) {
        for (int i = 0; i < ns; i++) {
            int seen = 0, count = 0;
            float sum = 0;
            for (int j = 0; j < i; j++) {
                if (!strcmp(services[i].type, services[j].type)) seen = 1;
            }
            if (seen) continue;
            for (int j = 0; j < ns; j++) {
                if (!strcmp(services[i].type, services[j].type)) {
                    count++;
                    sum += services[j].total;
                }
            }
            printf("%s: %d jobs, Rs %.2f billed\n", services[i].type, count, sum);
        }
        return;
    }

    if (ch == 3 || ch == 4) {
        for (int i = 0; i < ns; i++) {
            if ((ch == 3 && services[i].status != COMPLETED) ||
                (ch == 4 && services[i].status == COMPLETED)) {
                printf("Service %d | %s | Rs %.2f\n",
                       services[i].serviceId, services[i].type, services[i].total);
            }
        }
        return;
    }

    puts("Invalid report option.");
}
```

---

## 7. `dashboard.c`
```c
#include "service.h"

void dashboard(void) {
    int vehicles = 0, pending = 0, progress = 0, done = 0;
    float revenue = 0;

    for (int i = 0; i < nc; i++) {
        vehicles += customers[i].hasVehicle;
    }
    for (int i = 0; i < ns; i++) {
        if (services[i].status == PENDING) pending++;
        else if (services[i].status == IN_PROGRESS) progress++;
        else {
            done++;
            revenue += services[i].total;
        }
    }

    printf("\n--- SERVICE CENTRE DASHBOARD ---\nCustomers: %d\nVehicles: %d\nService requests: %d\nPending: %d\nIn Progress: %d\nCompleted: %d\nVehicles currently in service: %d\nCompleted service revenue: Rs %.2f\n",
           nc, vehicles, ns, pending, progress, done, progress, revenue);
}
```

---

## 8. `file_handler.c`
```c
#include "service.h"

void saveData(void) {
    FILE *f = fopen("customers.txt", "w");
    if (!f) {
        puts("Cannot save customers.");
        return;
    }
    for (int i = 0; i < nc; i++) {
        Customer *c = &customers[i];
        fprintf(f, "%d|%s|%s|%d|%s|%s|%s\n",
                c->customerId, c->name, c->contact, c->hasVehicle,
                c->vehicle.number, c->vehicle.type, c->vehicle.model);
    }
    fclose(f);

    f = fopen("services.txt", "w");
    if (!f) {
        puts("Cannot save services.");
        return;
    }
    for (int i = 0; i < ns; i++) {
        ServiceRecord *s = &services[i];
        fprintf(f, "%d|%d|%d|%d|%d|%s|%s|%.2f|%.2f|%.2f|%d\n",
                s->serviceId, s->customerId, s->date.day, s->date.month, s->date.year,
                s->type, s->parts, s->labour, s->partsCost, s->total, s->status);
    }
    fclose(f);
    puts("Records saved.");
}

void loadData(void) {
    FILE *f;
    char line[512];
    free(customers);
    free(services);
    customers = NULL;
    services = NULL;
    nc = ns = 0;

    f = fopen("customers.txt", "r");
    if (f) {
        while (fgets(line, sizeof line, f)) {
            Customer c = {0};
            if (sscanf(line, "%d|%49[^|]|%19[^|]|%d|%19[^|]|%19[^|]|%29[^\n]",
                       &c.customerId, c.name, c.contact, &c.hasVehicle,
                       c.vehicle.number, c.vehicle.type, c.vehicle.model) != 7)
                continue;
            if (c.customerId <= 0 || findCustomer(c.customerId) >= 0 || strlen(c.contact) != 10)
                continue;
            Customer *p = realloc(customers, (nc + 1) * sizeof *p);
            if (!p) break;
            customers = p;
            customers[nc++] = c;
        }
        fclose(f);
    }

    f = fopen("services.txt", "r");
    if (f) {
        while (fgets(line, sizeof line, f)) {
            ServiceRecord s = {0};
            int status;
            if (sscanf(line, "%d|%d|%d|%d|%d|%39[^|]|%99[^|]|%f|%f|%f|%d",
                       &s.serviceId, &s.customerId, &s.date.day, &s.date.month, &s.date.year,
                       s.type, s.parts, &s.labour, &s.partsCost, &s.total, &status) != 11)
                continue;
            if (s.serviceId <= 0 || findService(s.serviceId) >= 0 || findCustomer(s.customerId) < 0 ||
                s.labour < MIN_LABOUR_CHARGE || s.partsCost < 0 || status < 0 || status > 2)
                continue;
            s.status = (ServiceStatus)status;
            s.total = calculateServiceCost(&s);
            ServiceRecord *p = realloc(services, (ns + 1) * sizeof *p);
            if (!p) break;
            services = p;
            services[ns++] = s;
        }
        fclose(f);
    }

    printf("Loaded %d customers and %d services.\n", nc, ns);
}

void exportReport(void) {
    FILE *f = fopen("service_report.txt", "w");
    if (!f) {
        puts("Export failed.");
        return;
    }
    for (int i = 0; i < nc; i++) {
        float total = 0;
        fprintf(f, "Customer %d: %s\n", customers[i].customerId, customers[i].name);
        for (int j = 0; j < ns; j++) {
            if (services[j].customerId == customers[i].customerId) {
                fprintf(f, "  Service %d: %s Rs %.2f\n",
                        services[j].serviceId, services[j].type, services[j].total);
                total += services[j].total;
            }
        }
        fprintf(f, "  Total billed: Rs %.2f\n", total);
    }
    fclose(f);
    puts("Exported service_report.txt");
}
```