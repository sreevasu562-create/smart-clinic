# Smart Clinic Management System - Database Schema Design

## MySQL Database Design

### Table 1: doctors
| Field | Data Type | Constraints |
|-------|-----------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(100) | UNIQUE, NOT NULL |
| password | VARCHAR(255) | NOT NULL |
| speciality | VARCHAR(100) | NOT NULL |
| phone | VARCHAR(20) | NOT NULL |
| available_times | TEXT | NULL |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

```sql
CREATE TABLE doctors (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    speciality VARCHAR(100) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    available_times TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Table 2: patients
| Field | Data Type | Constraints |
|-------|-----------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(100) | UNIQUE, NOT NULL |
| password | VARCHAR(255) | NOT NULL |
| phone | VARCHAR(20) | NOT NULL |
| date_of_birth | DATE | NULL |

```sql
CREATE TABLE patients (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    date_of_birth DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Table 3: appointments
| Field | Data Type | Constraints |
|-------|-----------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| doctor_id | BIGINT | FOREIGN KEY REFERENCES doctors(id) |
| patient_id | BIGINT | FOREIGN KEY REFERENCES patients(id) |
| appointment_time | DATETIME | NOT NULL |
| status | VARCHAR(50) | DEFAULT 'SCHEDULED' |
| notes | TEXT | NULL |

```sql
CREATE TABLE appointments (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    doctor_id BIGINT NOT NULL,
    patient_id BIGINT NOT NULL,
    appointment_time DATETIME NOT NULL,
    status VARCHAR(50) DEFAULT 'SCHEDULED',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (doctor_id) REFERENCES doctors(id),
    FOREIGN KEY (patient_id) REFERENCES patients(id)
);
```

### Table 4: prescriptions
| Field | Data Type | Constraints |
|-------|-----------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| appointment_id | BIGINT | FOREIGN KEY REFERENCES appointments(id) |
| doctor_id | BIGINT | FOREIGN KEY REFERENCES doctors(id) |
| patient_id | BIGINT | FOREIGN KEY REFERENCES patients(id) |
| medication | VARCHAR(255) | NOT NULL |
| dosage | VARCHAR(100) | NOT NULL |
| instructions | TEXT | NULL |

```sql
CREATE TABLE prescriptions (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    appointment_id BIGINT NOT NULL,
    doctor_id BIGINT NOT NULL,
    patient_id BIGINT NOT NULL,
    medication VARCHAR(255) NOT NULL,
    dosage VARCHAR(100) NOT NULL,
    instructions TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (appointment_id) REFERENCES appointments(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id),
    FOREIGN KEY (patient_id) REFERENCES patients(id)
);
```

### Table 5: admins
```sql
CREATE TABLE admins (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Stored Procedures

### GetDailyAppointmentReportByDoctor
```sql
DELIMITER //
CREATE PROCEDURE GetDailyAppointmentReportByDoctor(IN report_date DATE)
BEGIN
    SELECT d.name AS doctor_name,
           COUNT(a.id) AS total_appointments,
           report_date AS report_date
    FROM doctors d
    LEFT JOIN appointments a ON d.id = a.doctor_id
    AND DATE(a.appointment_time) = report_date
    GROUP BY d.id, d.name
    ORDER BY total_appointments DESC;
END //
DELIMITER ;
```

### GetDoctorWithMostPatientsByMonth
```sql
DELIMITER //
CREATE PROCEDURE GetDoctorWithMostPatientsByMonth(IN month INT, IN year INT)
BEGIN
    SELECT d.name AS doctor_name,
           COUNT(DISTINCT a.patient_id) AS total_patients
    FROM doctors d
    JOIN appointments a ON d.id = a.doctor_id
    WHERE MONTH(a.appointment_time) = month
    AND YEAR(a.appointment_time) = year
    GROUP BY d.id, d.name
    ORDER BY total_patients DESC
    LIMIT 1;
END //
DELIMITER ;
```

### GetDoctorWithMostPatientsByYear
```sql
DELIMITER //
CREATE PROCEDURE GetDoctorWithMostPatientsByYear(IN year INT)
BEGIN
    SELECT d.name AS doctor_name,
           COUNT(DISTINCT a.patient_id) AS total_patients
    FROM doctors d
    JOIN appointments a ON d.id = a.doctor_id
    WHERE YEAR(a.appointment_time) = year
    GROUP BY d.id, d.name
    ORDER BY total_patients DESC
    LIMIT 1;
END //
DELIMITER ;
```
