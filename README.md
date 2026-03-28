# 🚀 AWS Secure VPC Architecture

![Architecture](architecture.png)

---

## 📌 Overview
This project demonstrates a secure Virtual Private Cloud (VPC) architecture that isolates public and private resources for enhanced security.

---

## 🏗 Architecture

Internet  
↓  
Internet Gateway  
↓  
Public Subnet (EC2)  
↓  
Private Subnet (RDS)  

---

## 🧰 Services Used

- VPC → Network isolation  
- EC2 → Web server  
- RDS → Database  
- Internet Gateway → Public access  
- Security Groups → Access control  

---

## ⚙️ How It Works

1. User accesses web server via Internet  
2. Request enters through Internet Gateway  
3. EC2 in public subnet handles request  
4. EC2 communicates with RDS in private subnet  
5. Database is not exposed to internet  

---

## 🔐 Security

- Database in private subnet  
- No direct public access to RDS  
- Security groups restrict traffic  
- Network isolation using VPC  

---

## 💰 Cost Optimization

- Efficient subnet design  
- Controlled access reduces unnecessary usage  

---

## 📈 Scalability

- Can integrate Auto Scaling  
- Expand subnets for growth  

---

## ⚠️ Failure Scenario

- If EC2 fails → can replace instance  
- If subnet fails → design supports expansion  

---

## 📂 Project Structure

aws-secure-vpc-architecture  
│  
├── architecture.png  
└── README.md  

---

## 🧠 Key Learnings

- Network security design  
- Public vs Private subnet  
- AWS VPC architecture  
- Secure cloud deployment  

---

## 👨‍💻 Author

Akash  
AWS Certified Solutions Architect – Associate  

GitHub: https://github.com/akashmca29  

---

## ⭐ Conclusion

This project demonstrates designing secure cloud environments using AWS VPC by isolating resources and controlling access.
