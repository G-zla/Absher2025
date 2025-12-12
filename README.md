# Absher2025
مشروع لتطوير تجربة المستخدم في منصة أبشر



<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أبشر - بوابة الخدمات الإلكترونية</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-green: #006400;
            --secondary-green: #008000;
            --light-green: #e6f4e6;
            --dark-green: #004d00;
            --accent-green: #32cd32;
            --dark-gray: #333333;
            --medium-gray: #777777;
            --light-gray: #f3f4f6;
            --white: #ffffff;
            --yellow: #ffcc00;
            --orange: #ff9900;
            --red: #cc0000;
            --blue: #0066cc;
            --purple: #663399;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }
        
        body {
            background-color: #f9fafb;
            color: var(--dark-gray);
            direction: rtl;
            font-size: 18px;
            line-height: 1.6;
            transition: all 0.3s ease;
        }
        
        /* شريط أدوات الوصول لكبار السن */
        .senior-access-bar {
            background-color: var(--primary-green);
            color: white;
            padding: 8px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 16px;
            position: relative;
            z-index: 2000;
            border-bottom: 2px solid var(--accent-green);
        }
        
        .access-controls {
            display: flex;
            gap: 8px;
            align-items: center;
        }
        
        .access-btn {
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: all 0.3s;
        }
        
        .access-btn:hover {
            background-color: rgba(255, 255, 255, 0.3);
            transform: translateY(-2px);
        }
        
        .access-btn.active {
            background-color: var(--accent-green);
            color: var(--dark-green);
            font-weight: bold;
        }
        
        .senior-help {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .help-item {
            display: flex;
            align-items: center;
            gap: 5px;
            cursor: pointer;
            padding: 5px 10px;
            border-radius: 5px;
            transition: background-color 0.3s;
        }
        
        .help-item:hover {
            background-color: rgba(255, 255, 255, 0.1);
        }
        
        .emergency-call {
            background-color: var(--red);
            color: white;
            padding: 8px 15px;
            border-radius: 5px;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .emergency-call:hover {
            background-color: #b30000;
            transform: scale(1.05);
        }
        
        /* زر إظهار/إخفاء أدوات الوصول */
        .toggle-access-btn {
            position: fixed;
            top: 15px;
            left: 15px;
            background-color: var(--primary-green);
            color: white;
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            font-size: 1.5rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            z-index: 2001;
            transition: all 0.3s;
        }
        
        .toggle-access-btn:hover {
            background-color: var(--dark-green);
            transform: scale(1.1);
        }
        
        /* نافذة المساعدة العائمة */
        .floating-help {
            position: fixed;
            bottom: 100px;
            left: 30px;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            z-index: 1002;
            width: 350px;
            display: none;
            flex-direction: column;
            overflow: hidden;
            border: 3px solid var(--primary-green);
        }
        
        .floating-help.active {
            display: flex;
        }
        
        .help-header {
            background-color: var(--primary-green);
            color: white;
            padding: 15px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        
        .close-help {
            background: none;
            border: none;
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
        }
        
        .help-content {
            padding: 20px;
            max-height: 400px;
            overflow-y: auto;
        }
        
        .help-section {
            margin-bottom: 20px;
        }
        
        .help-section h4 {
            color: var(--primary-green);
            margin-bottom: 10px;
            padding-bottom: 5px;
            border-bottom: 2px solid var(--light-green);
        }
        
        .help-option {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 10px;
            border-radius: 8px;
            cursor: pointer;
            margin-bottom: 8px;
            transition: background-color 0.2s;
        }
        
        .help-option:hover {
            background-color: var(--light-green);
        }
        
        .help-icon {
            width: 40px;
            height: 40px;
            border-radius: 8px;
            background-color: var(--light-green);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-green);
            font-size: 1.2rem;
        }
        
        /* الشريط العلوي الرئيسي - مع الخدمات الحكومية على اليمين */
        .main-header {
            background-color: var(--white);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        
        .top-bar {
            padding: 1rem 2rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        
        /* الجانب الأيسر: الشعارات */
        .logo-section {
            display: flex;
            align-items: center;
            gap: 1rem;
        }
        
        .logo-divider {
            width: 3px;
            height: 40px;
            background-color: var(--medium-gray);
            margin: 0 1rem;
        }
        
        .logo {
            height: 40px;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            font-size: 2rem;
            color: var(--primary-green);
        }
        
        .logo-text {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--primary-green);
            margin-right: 0.5rem;
        }
        
        /* الجانب الأوسط: أيقونات سريعة */
        .center-icons {
            display: flex;
            gap: 2rem;
            flex: 1;
            justify-content: center;
        }
        
        .center-icon-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            cursor: pointer;
            padding: 0.5rem 1rem;
            border-radius: 8px;
            transition: background-color 0.2s;
            min-width: 80px;
        }
        
        .center-icon-item:hover {
            background-color: var(--light-green);
        }
        
        .center-icon {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            background-color: var(--light-green);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-green);
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }
        
        .center-icon-item span {
            font-size: 1rem;
            color: var(--dark-green);
            font-weight: 600;
        }
        
        /* الجانب الأيمن: الملف الشخصي والخدمات الحكومية */
        .right-section {
            display: flex;
            align-items: center;
            gap: 1.5rem;
        }
        
        .user-profile {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            cursor: pointer;
            color: var(--primary-green);
            font-size: 1.1rem;
            padding: 0.5rem 1rem;
            border-radius: 8px;
            transition: background-color 0.2s;
        }
        
        .user-profile:hover {
            background-color: var(--light-green);
        }
        
        .user-avatar {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background-color: var(--light-green);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-green);
            font-size: 1.3rem;
            border: 2px solid var(--secondary-green);
        }
        
        /* زر الخدمات الحكومية */
        .services-dropdown-btn {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            background-color: var(--primary-green);
            color: white;
            border: none;
            padding: 0.7rem 1.2rem;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1.1rem;
            transition: background-color 0.2s;
            min-width: 160px;
        }
        
        .services-dropdown-btn:hover {
            background-color: var(--dark-green);
        }
        
        .services-dropdown {
            display: none;
            position: absolute;
            top: 100%;
            left: 1.5rem;
            width: 350px;
            background-color: var(--white);
            border: 2px solid #e5e7eb;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            z-index: 1000;
            max-height: 400px;
            overflow-y: auto;
        }
        
        .services-dropdown.active {
            display: block;
        }
        
        .service-dropdown-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 1rem 1.2rem;
            border-bottom: 2px solid #f3f4f6;
            cursor: pointer;
            transition: background-color 0.2s;
        }
        
        .service-dropdown-item:last-child {
            border-bottom: none;
        }
        
        .service-dropdown-item:hover {
            background-color: var(--light-green);
        }
        
        .service-dropdown-icon {
            width: 45px;
            height: 45px;
            border-radius: 10px;
            background-color: var(--light-green);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-green);
            font-size: 1.3rem;
        }
        
        .service-dropdown-item h4 {
            color: var(--dark-green);
            margin-bottom: 0.3rem;
            font-size: 1.1rem;
        }
        
        .service-dropdown-item p {
            color: #666;
            font-size: 0.95rem;
        }
        
        /* التنقل الرئيسي */
        .main-container {
            display: flex;
            min-height: calc(100vh - 140px);
        }
        
        .sidebar {
            width: 250px;
            background-color: var(--primary-green);
            color: var(--white);
            padding: 1.5rem 0;
            flex-shrink: 0;
        }
        
        .nav-item {
            padding: 1rem 1.5rem;
            display: flex;
            align-items: center;
            gap: 1rem;
            cursor: pointer;
            transition: background-color 0.2s;
            font-size: 1.1rem;
            margin-bottom: 5px;
        }
        
        .nav-item:hover {
            background-color: rgba(255, 255, 255, 0.15);
        }
        
        .nav-item.active {
            background-color: var(--secondary-green);
            border-right: 5px solid var(--yellow);
        }
        
        .nav-item i {
            width: 25px;
            text-align: center;
            font-size: 1.2rem;
        }
        
        /* المحتوى الرئيسي */
        .content {
            flex-grow: 1;
            padding: 2rem;
            overflow-y: auto;
        }
        
        /* قائمة التوصيات */
        .recommendations {
            margin-bottom: 2rem;
        }
        
        .section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 1.2rem;
        }
        
        .section-title h2 {
            font-size: 1.5rem;
            color: var(--primary-green);
            position: relative;
            padding-right: 15px;
        }
        
        .section-title h2:after {
            content: "";
            position: absolute;
            right: 0;
            top: 50%;
            transform: translateY(-50%);
            width: 5px;
            height: 25px;
            background-color: var(--accent-green);
            border-radius: 3px;
        }
        
        .see-all {
            color: var(--secondary-green);
            text-decoration: none;
            font-size: 1rem;
            font-weight: 600;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            transition: background-color 0.2s;
        }
        
        .see-all:hover {
            text-decoration: underline;
            background-color: var(--light-green);
        }
        
        .recommendation-cards {
            display: flex;
            gap: 1.2rem;
            overflow-x: auto;
            padding-bottom: 0.8rem;
        }
        
        .recommendation-card {
            background-color: var(--white);
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 100, 0, 0.1);
            padding: 1.5rem;
            min-width: 280px;
            flex-shrink: 0;
            border-top: 5px solid var(--accent-green);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .recommendation-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 16px rgba(0, 100, 0, 0.15);
        }
        
        .card-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 0.8rem;
        }
        
        .card-icon {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            background-color: var(--light-green);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-green);
            font-size: 1.3rem;
        }
        
        .card-date {
            font-size: 0.95rem;
            color: var(--medium-gray);
            background-color: #f1f1f1;
            padding: 0.3rem 0.8rem;
            border-radius: 15px;
        }
        
        .recommendation-card h3 {
            color: var(--dark-green);
            margin-bottom: 0.5rem;
            font-size: 1.2rem;
        }
        
        .recommendation-card p {
            color: #666;
            font-size: 1rem;
            line-height: 1.6;
        }
        
        /* المحتوى الرئيسي */
        .main-content {
            display: flex;
            gap: 2rem;
        }
        
        /* جدول التذكيرات */
        .reminders-section {
            flex: 2;
        }
        
        .reminders-table {
            width: 100%;
            background-color: var(--white);
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 100, 0, 0.1);
            overflow: hidden;
            border: 2px solid #e5e7eb;
        }
        
        .reminders-table table {
            width: 100%;
            border-collapse: collapse;
        }
        
        .reminders-table th {
            background-color: var(--light-green);
            color: var(--primary-green);
            padding: 1.2rem;
            text-align: right;
            border-bottom: 2px solid #d1d5db;
            font-weight: 700;
            font-size: 1.1rem;
        }
        
        .reminders-table td {
            padding: 1.2rem;
            border-bottom: 2px solid #f3f4f6;
            font-size: 1rem;
        }
        
        .reminders-table tr:last-child td {
            border-bottom: none;
        }
        
        .reminders-table tr:hover {
            background-color: #f9fafb;
        }
        
        .reminder-type {
            display: flex;
            align-items: center;
            gap: 0.8rem;
        }
        
        .type-icon {
            width: 40px;
            height: 40px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1rem;
        }
        
        .passport {
            background-color: var(--secondary-green);
        }
        
        .id {
            background-color: var(--accent-green);
        }
        
        .hospital {
            background-color: var(--orange);
        }
        
        .fine {
            background-color: var(--red);
        }
        
        .reminder-status {
            padding: 0.5rem 1rem;
            border-radius: 20px;
            font-size: 0.95rem;
            font-weight: 600;
        }
        
        .status-upcoming {
            background-color: #fff8e1;
            color: #ff8f00;
            border: 1px solid #ffcc80;
        }
        
        .status-urgent {
            background-color: #ffebee;
            color: #d32f2f;
            border: 1px solid #ef9a9a;
        }
        
        /* الخدمات السريعة */
        .quick-services {
            flex: 1;
        }
        
        .services-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.2rem;
            margin-bottom: 2rem;
        }
        
        .service-card {
            background-color: var(--white);
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 100, 0, 0.1);
            padding: 1.5rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            border: 2px solid #e5e7eb;
        }
        
        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 16px rgba(0, 100, 0, 0.15);
        }
        
        .service-icon {
            width: 70px;
            height: 70px;
            border-radius: 12px;
            background-color: var(--light-green);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-green);
            font-size: 1.8rem;
            margin-bottom: 1rem;
            border: 2px solid rgba(0, 100, 0, 0.1);
        }
        
        .service-card h3 {
            color: var(--dark-green);
            margin-bottom: 0.5rem;
            font-size: 1.2rem;
        }
        
        .service-card p {
            color: #666;
            font-size: 1rem;
        }
        
        /* خدمات أخرى */
        .other-services {
            background-color: var(--white);
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 100, 0, 0.1);
            padding: 1.5rem;
            border: 2px solid #e5e7eb;
        }
        
        .other-services-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }
        
        .other-service {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 0.8rem;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.2s;
            font-size: 1.1rem;
        }
        
        .other-service:hover {
            background-color: var(--light-green);
        }
        
        .other-service-icon {
            width: 45px;
            height: 45px;
            border-radius: 8px;
            background-color: var(--light-green);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-green);
            font-size: 1.2rem;
        }
        
        /* التذييل */
        .footer {
            background-color: var(--primary-green);
            color: white;
            text-align: center;
            padding: 1.5rem;
            margin-top: 2rem;
            font-size: 1rem;
            line-height: 1.8;
        }
        
        /* التجاوب مع الشاشات الصغيرة */
        @media (max-width: 1200px) {
            .main-content {
                flex-direction: column;
            }
            
            .senior-access-bar {
                flex-direction: column;
                gap: 10px;
                padding: 10px;
            }
            
            .access-controls {
                flex-wrap: wrap;
                justify-content: center;
            }
        }
        
        @media (max-width: 992px) {
            .main-container {
                flex-direction: column;
            }
            
            .sidebar {
                width: 100%;
                display: flex;
                overflow-x: auto;
                padding: 1rem;
            }
            
            .nav-item {
                flex-shrink: 0;
                padding: 0.8rem 1.2rem;
            }
            
            .center-icons {
                display: none;
            }
            
            .services-dropdown-btn {
                font-size: 1rem;
                padding: 0.6rem 1rem;
            }
            
            .floating-help {
                width: 300px;
                left: 20px;
                bottom: 120px;
            }
        }
        
        @media (max-width: 768px) {
            .top-bar {
                padding: 0.8rem 1rem;
                flex-wrap: wrap;
            }
            
            .logo-text {
                font-size: 1.5rem;
            }
            
            .logo i {
                font-size: 1.5rem;
            }
            
            .logo-divider {
                height: 30px;
                margin: 0 0.5rem;
            }
            
            .content {
                padding: 1.5rem;
            }
            
            .services-grid {
                grid-template-columns: 1fr;
            }
            
            .other-services-grid {
                grid-template-columns: 1fr;
            }
            
            .recommendation-card {
                min-width: 250px;
            }
            
            .right-section {
                width: 100%;
                justify-content: space-between;
                margin-top: 0.8rem;
            }
            
            .senior-help {
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .emergency-call {
                padding: 6px 10px;
                font-size: 14px;
            }
        }
        
        /* تخصيص شريط التمرير */
        ::-webkit-scrollbar {
            width: 10px;
            height: 10px;
        }
        
        ::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 5px;
        }
        
        ::-webkit-scrollbar-thumb {
            background: var(--secondary-green);
            border-radius: 5px;
        }
        
        ::-webkit-scrollbar-thumb:hover {
            background: var(--primary-green);
        }
        
        /* ميزات خاصة لكبار السن */
        .high-contrast {
            background-color: #000 !important;
            color: #fff !important;
        }
        
        .high-contrast-text {
            color: #000 !important;
            background-color: #fff !important;
        }
        
        .large-text-mode {
            font-size: 22px !important;
        }
        
        .large-text-mode .logo-text {
            font-size: 2rem !important;
        }
        
        .large-text-mode .center-icon-item span,
        .large-text-mode .user-profile,
        .large-text-mode .services-dropdown-btn,
        .large-text-mode .nav-item,
        .large-text-mode .section-title h2,
        .large-text-mode .see-all,
        .large-text-mode .recommendation-card h3,
        .large-text-mode .recommendation-card p,
        .large-text-mode .reminders-table th,
        .large-text-mode .reminders-table td,
        .large-text-mode .service-card h3,
        .large-text-mode .service-card p,
        .large-text-mode .other-service,
        .large-text-mode .footer {
            font-size: 1.3rem !important;
        }
        
        .simple-mode .recommendation-cards,
        .simple-mode .services-grid,
        .simple-mode .other-services-grid {
            flex-direction: column;
            display: flex !important;
        }
        
        .simple-mode .recommendation-card,
        .simple-mode .service-card {
            min-width: 100% !important;
            margin-bottom: 1rem;
        }
        
        .read-aloud-mode .reminders-table td,
        .read-aloud-mode .recommendation-card,
        .read-aloud-mode .service-card {
            border: 2px dashed var(--blue) !important;
        }
        
        .dyslexia-font {
            font-family: 'Comic Sans MS', 'Arial Rounded MT Bold', sans-serif !important;
            letter-spacing: 1px;
        }
        
        .reduced-motion * {
            animation-duration: 0.01ms !important;
            animation-iteration-count: 1 !important;
            transition-duration: 0.01ms !important;
        }
        
        .cursor-highlight {
            cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="yellow" opacity="0.5"/></svg>') 20 20, auto !important;
        }
        
        /* زر الشات العائم لكبار السن */
        .chatbot-floating-btn {
            position: fixed;
            bottom: 30px;
            left: 30px;
            width: 70px;
            height: 70px;
            background-color: var(--blue);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.8rem;
            cursor: pointer;
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.3);
            z-index: 1001;
            transition: all 0.3s;
            border: 3px solid white;
        }
        
        .chatbot-floating-btn:hover {
            background-color: #0052a3;
            transform: scale(1.15);
        }
        
        /* نافذة الشات العائمة */
        .chatbot-window {
            position: fixed;
            bottom: 110px;
            left: 30px;
            width: 380px;
            height: 550px;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            z-index: 1002;
            display: none;
            flex-direction: column;
            overflow: hidden;
            border: 3px solid var(--blue);
        }
        
        .chatbot-window.active {
            display: flex;
        }
        
        .chatbot-window-header {
            background-color: var(--blue);
            color: white;
            padding: 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        
        .close-chat {
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
            padding: 5px;
        }
        
        .chatbot-window-messages {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
            background-color: #fafafa;
            font-size: 1.1rem;
        }
        
        .chatbot-window-input {
            padding: 15px;
            border-top: 2px solid #e0e0e0;
            display: flex;
            gap: 15px;
            background-color: white;
        }
        
        .chatbot-window-input input {
            flex: 1;
            padding: 12px 15px;
            border: 2px solid #e0e0e0;
            border-radius: 25px;
            outline: none;
            font-size: 1.1rem;
        }
        
        /* رسائل الشات */
        .chat-message {
            display: flex;
            max-width: 85%;
            margin-bottom: 15px;
            animation: fadeIn 0.3s ease-in-out;
        }
        
        .chat-message.user {
            align-self: flex-end;
            flex-direction: row-reverse;
            margin-left: auto;
        }
        
        .chat-message.bot {
            align-self: flex-start;
        }
        
        .chat-message-content {
            padding: 15px 20px;
            border-radius: 20px;
            line-height: 1.6;
            font-size: 1.1rem;
        }
        
        .chat-message.user .chat-message-content {
            background-color: #e6f4e6;
            color: #004d00;
            border: 1px solid #c8e6c9;
        }
        
        .chat-message.bot .chat-message-content {
            background-color: #f5f5f5;
            color: #333;
            border: 1px solid #e0e0e0;
        }
        
        /* مؤشر الكتابة */
        .typing-indicator {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 15px 20px;
            background-color: #f5f5f5;
            border-radius: 20px;
            width: fit-content;
            margin-bottom: 15px;
        }
        
        .typing-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background-color: #999;
            animation: typing 1.4s infinite ease-in-out;
        }
        
        @keyframes typing {
            0%, 80%, 100% { transform: scale(0.8); opacity: 0.5; }
            40% { transform: scale(1); opacity: 1; }
        }
        
        /* زر الإرسال في الشات */
        .chat-send-btn {
            background-color: var(--blue);
            color: white;
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
            transition: background-color 0.3s;
        }
        
        .chat-send-btn:hover {
            background-color: #0052a3;
        }
        
        /* إشعار صوتي */
        .audio-notification {
            position: fixed;
            bottom: 180px;
            left: 30px;
            background-color: var(--purple);
            color: white;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
            z-index: 1003;
            display: none;
            align-items: center;
            gap: 10px;
            max-width: 300px;
        }
        
        .audio-notification.active {
            display: flex;
        }
        
        .close-audio {
            background: none;
            border: none;
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
            margin-right: auto;
        }
        
        /* مؤشر القراءة */
        .reading-guide {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background-color: var(--accent-green);
            z-index: 999;
            display: none;
        }
        
        .reading-guide.active {
            display: block;
        }
        
        /* زر التمرير السريع للأعلى */
        .scroll-to-top {
            position: fixed;
            bottom: 120px;
            right: 30px;
            background-color: var(--orange);
            color: white;
            border: none;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            font-size: 1.5rem;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
            z-index: 1000;
            display: none;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        
        .scroll-to-top.active {
            display: flex;
        }
        
        .scroll-to-top:hover {
            background-color: #e68900;
            transform: scale(1.1);
        }
    </style>
</head>
<body>
    <!-- شريط أدوات الوصول لكبار السن -->
    <div class="senior-access-bar" id="seniorAccessBar">
        <div class="access-controls">
            <button class="access-btn" id="zoomInBtn" title="تكبير النص">
                <i class="fas fa-search-plus"></i> تكبير
            </button>
            <button class="access-btn" id="zoomOutBtn" title="تصغير النص">
                <i class="fas fa-search-minus"></i> تصغير
            </button>
            <button class="access-btn" id="highContrastBtn" title="تباين عالي">
                <i class="fas fa-adjust"></i> تباين
            </button>
            <button class="access-btn" id="simpleModeBtn" title="وضع بسيط">
                <i class="fas fa-eye"></i> بسيط
            </button>
            <button class="access-btn" id="readAloudBtn" title="قراءة النص">
                <i class="fas fa-volume-up"></i> قراءة
            </button>
            <button class="access-btn" id="dyslexiaFontBtn" title="خط للديسلكسيا">
                <i class="fas fa-font"></i> خط خاص
            </button>
            <button class="access-btn" id="cursorHighlightBtn" title="تسليط الضوء على المؤشر">
                <i class="fas fa-mouse-pointer"></i> مؤشر
            </button>
            <button class="access-btn" id="reduceMotionBtn" title="تقليل الحركة">
                <i class="fas fa-running"></i> حركة أقل
            </button>
        </div>
        
        <div class="senior-help">
            <div class="help-item" id="showHelpBtn">
                <i class="fas fa-question-circle"></i>
                <span>مساعدة</span>
            </div>
            <div class="help-item" id="voiceGuideBtn">
                <i class="fas fa-assistive-listening-systems"></i>
                <span>دليل صوتي</span>
            </div>
            <div class="emergency-call" id="emergencyCallBtn">
                <i class="fas fa-phone-alt"></i>
                <span>اتصل بالدعم</span>
            </div>
        </div>
    </div>
    
    <!-- زر إظهار/إخفاء أدوات الوصول -->
    <button class="toggle-access-btn" id="toggleAccessBtn" title="إظهار/إخفاء أدوات الوصول">
        <i class="fas fa-universal-access"></i>
    </button>
    
    <!-- نافذة المساعدة العائمة -->
    <div class="floating-help" id="floatingHelp">
        <div class="help-header">
            <h3>مركز المساعدة لكبار السن</h3>
            <button class="close-help" id="closeHelpBtn">
                <i class="fas fa-times"></i>
            </button>
        </div>
        <div class="help-content">
            <div class="help-section">
                <h4>كيفية الاستخدام</h4>
                <div class="help-option" data-help="login-help">
                    <div class="help-icon">
                        <i class="fas fa-sign-in-alt"></i>
                    </div>
                    <div>
                        <strong>تسجيل الدخول</strong>
                        <p>طريقة تسجيل الدخول إلى حساب أبشر</p>
                    </div>
                </div>
                <div class="help-option" data-help="renew-id-help">
                    <div class="help-icon">
                        <i class="fas fa-id-card"></i>
                    </div>
                    <div>
                        <strong>تجديد الهوية</strong>
                        <p>خطوات تجديد الهوية الوطنية</p>
                    </div>
                </div>
                <div class="help-option" data-help="pay-fine-help">
                    <div class="help-icon">
                        <i class="fas fa-car"></i>
                    </div>
                    <div>
                        <strong>دفع مخالفة</strong>
                        <p>كيفية دفع المخالفات المرورية</p>
                    </div>
                </div>
            </div>
            
            <div class="help-section">
                <h4>الدعم والمساعدة</h4>
                <div class="help-option" data-help="video-call-help">
                    <div class="help-icon">
                        <i class="fas fa-video"></i>
                    </div>
                    <div>
                        <strong>مكالمة فيديو</strong>
                        <p>التواصل مع الدعم عبر الفيديو</p>
                    </div>
                </div>
                <div class="help-option" data-help="home-visit-help">
                    <div class="help-icon">
                        <i class="fas fa-home"></i>
                    </div>
                    <div>
                        <strong>زيارة منزلية</strong>
                        <p>طلب زيارة منزلية من المختص</p>
                    </div>
                </div>
                <div class="help-option" data-help="print-help">
                    <div class="help-icon">
                        <i class="fas fa-print"></i>
                    </div>
                    <div>
                        <strong>طباعة المستندات</strong>
                        <p>كيفية طباعة المستندات المهمة</p>
                    </div>
                </div>
            </div>
            
            <div class="help-section">
                <h4>الإعدادات الخاصة</h4>
                <div class="help-option" id="saveSettingsBtn">
                    <div class="help-icon">
                        <i class="fas fa-save"></i>
                    </div>
                    <div>
                        <strong>حفظ الإعدادات</strong>
                        <p>حفظ إعداداتك المفضلة</p>
                    </div>
                </div>
                <div class="help-option" id="resetSettingsBtn">
                    <div class="help-icon">
                        <i class="fas fa-undo"></i>
                    </div>
                    <div>
                        <strong>إعادة التعيين</strong>
                        <p>إعادة الإعدادات إلى الوضع الافتراضي</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- زر التمرير السريع للأعلى -->
    <button class="scroll-to-top" id="scrollToTopBtn">
        <i class="fas fa-chevron-up"></i>
    </button>
    
    <!-- مؤشر القراءة -->
    <div class="reading-guide" id="readingGuide"></div>
    
    <!-- إشعار صوتي -->
    <div class="audio-notification" id="audioNotification">
        <i class="fas fa-volume-up"></i>
        <span id="audioMessage">جاري قراءة النص...</span>
        <button class="close-audio" id="closeAudioBtn">
            <i class="fas fa-times"></i>
        </button>
    </div>
    
    <!-- الشريط العلوي الرئيسي -->
    <header class="main-header">
        <div class="top-bar">
            <!-- الجانب الأيسر: الشعارات -->
            <div class="logo-section">
                <div class="logo">
                    <i class="fas fa-landmark"></i>
                    <span class="logo-text">وزارة الداخلية</span>
                </div>
                <div class="logo-divider"></div>
                <div class="logo">
                    <i class="fas fa-user-check"></i>
                    <span class="logo-text">أبشر</span>
                </div>
            </div>
            
            <!-- الجانب الأوسط: أيقونات سريعة -->
            <div class="center-icons">
                <div class="center-icon-item">
                    <div class="center-icon">
                        <i class="fas fa-bell"></i>
                    </div>
                    <span>الإشعارات</span>
                </div>
                
                <div class="center-icon-item">
                    <div class="center-icon">
                        <i class="fas fa-heartbeat"></i>
                    </div>
                    <span>صحتي</span>
                </div>
                
                <div class="center-icon-item">
                    <div class="center-icon">
                        <i class="fas fa-book"></i>
                    </div>
                    <span>دليل الخدمة</span>
                </div>
                
                <div class="center-icon-item">
                    <div class="center-icon">
                        <i class="fas fa-globe"></i>
                    </div>
                    <span>اللغة</span>
                </div>
            </div>
            
            <!-- الجانب الأيمن: الملف الشخصي والخدمات الحكومية -->
            <div class="right-section">
                <div class="user-profile">
                    <div class="user-avatar">
                        <i class="fas fa-user"></i>
                    </div>
                    <span>محمد أحمد</span>
                </div>
                
                <div class="services-dropdown-container">
                    <button class="services-dropdown-btn" id="servicesDropdownBtn">
                        <i class="fas fa-th-list"></i>
                        الخدمات الحكومية
                        <i class="fas fa-chevron-down" style="font-size: 1rem; margin-right: 0.5rem;"></i>
                    </button>
                    <div class="services-dropdown" id="servicesDropdown">
                        <div class="service-dropdown-item">
                            <div class="service-dropdown-icon">
                                <i class="fas fa-passport"></i>
                            </div>
                            <div>
                                <h4>جوازات السفر</h4>
                                <p>إصدار وتجديد جوازات السفر</p>
                            </div>
                        </div>
                        
                        <div class="service-dropdown-item">
                            <div class="service-dropdown-icon">
                                <i class="fas fa-id-card"></i>
                            </div>
                            <div>
                                <h4>الهوية الوطنية</h4>
                                <p>إصدار وتجديد الهوية الوطنية</p>
                            </div>
                        </div>
                        
                        <div class="service-dropdown-item">
                            <div class="service-dropdown-icon">
                                <i class="fas fa-car"></i>
                            </div>
                            <div>
                                <h4>المرور</h4>
                                <p>خدمات المرور والتراخيص</p>
                            </div>
                        </div>
                        
                        <div class="service-dropdown-item">
                            <div class="service-dropdown-icon">
                                <i class="fas fa-home"></i>
                            </div>
                            <div>
                                <h4>الإسكان</h4>
                                <p>خدمات الإسكان والدعم السكني</p>
                            </div>
                        </div>
                        
                        <div class="service-dropdown-item">
                            <div class="service-dropdown-icon">
                                <i class="fas fa-heartbeat"></i>
                            </div>
                            <div>
                                <h4>الخدمات الصحية</h4>
                                <p>المواعيد والتاريخ الطبي</p>
                            </div>
                        </div>
                        
                        <div class="service-dropdown-item">
                            <div class="service-dropdown-icon">
                                <i class="fas fa-graduation-cap"></i>
                            </div>
                            <div>
                                <h4>الخدمات التعليمية</h4>
                                <p>القبول والتسجيل في المؤسسات التعليمية</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </header>
    
    <!-- التنقل الرئيسي -->
    <div class="main-container">
        <!-- الشريط الجانبي الأيسر -->
        <nav class="sidebar">
            <div class="nav-item active">
                <i class="fas fa-tachometer-alt"></i>
                <span>لوحة معلومات</span>
            </div>
            <div class="nav-item">
                <i class="fas fa-user-edit"></i>
                <span>تعديل معلومات المستخدم</span>
            </div>
            <div class="nav-item">
                <i class="fas fa-bell"></i>
                <span>الإشعارات</span>
                <span style="margin-right: auto; background-color: var(--yellow); color: #000; border-radius: 50%; width: 25px; height: 25px; display: flex; align-items: center; justify-content: center; font-size: 0.9rem; font-weight: bold;">3</span>
            </div>
            <div class="nav-item">
                <i class="fas fa-book"></i>
                <span>دليل الخدمة</span>
            </div>
            <div class="nav-item">
                <i class="fas fa-heartbeat"></i>
                <span>صحتي</span>
            </div>
            <div class="nav-item">
                <i class="fas fa-globe"></i>
                <span>اللغة</span>
            </div>
            <div class="nav-item">
                <i class="fas fa-sign-out-alt"></i>
                <span>تسجيل الخروج</span>
            </div>
        </nav>
        
        <!-- المحتوى الرئيسي -->
        <main class="content">
            <!-- قائمة التوصيات -->
            <section class="recommendations">
                <div class="section-title">
                    <h2>التوصيات حسب الأكثر استعمالاً</h2>
                    <a href="#" class="see-all">عرض الكل</a>
                </div>
                
                <div class="recommendation-cards">
                    <div class="recommendation-card">
                        <div class="card-header">
                            <div class="card-icon">
                                <i class="fas fa-id-card"></i>
                            </div>
                            <div class="card-date">2 أيام متبقية</div>
                        </div>
                        <h3>تجديد الهوية الوطنية</h3>
                        <p>ستنتهي صلاحية هويتك الوطنية قريباً، قم بالتجديد الآن</p>
                    </div>
                    
                    <div class="recommendation-card">
                        <div class="card-header">
                            <div class="card-icon">
                                <i class="fas fa-car"></i>
                            </div>
                            <div class="card-date">5 أيام متبقية</div>
                        </div>
                        <h3>سداد مخالفة مرورية</h3>
                        <p>لديك مخالفة مرورية لم تسدد بعد، قم بالسداد الآن</p>
                    </div>
                    
                    <div class="recommendation-card">
                        <div class="card-header">
                            <div class="card-icon">
                                <i class="fas fa-passport"></i>
                            </div>
                            <div class="card-date">30 يوم متبقي</div>
                        </div>
                        <h3>تجديد جواز السفر</h3>
                        <p>ستنتهي صلاحية جواز سفرك قريباً، قم بالتجديد الآن</p>
                    </div>
                    
                    <div class="recommendation-card">
                        <div class="card-header">
                            <div class="card-icon">
                                <i class="fas fa-file-medical"></i>
                            </div>
                            <div class="card-date">غداً</div>
                        </div>
                        <h3>موعد طبي</h3>
                        <p>لديك موعد طبي في مستشفى الملك فهد غداً</p>
                    </div>
                </div>
            </section>
            
            <!-- المحتوى الرئيسي -->
            <div class="main-content">
                <!-- جدول التذكيرات -->
                <section class="reminders-section">
                    <div class="section-title">
                        <h2>تذكير بالمواعيد والخدمات</h2>
                      
                    </div>
                    
                    <div class="reminders-table">
                        <table>
                            <thead>
                                <tr>
                                    <th>نوع التذكير</th>
                                    <th>الوصف</th>
                                    <th>التاريخ</th>
                                    <th>الحالة</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td>
                                        <div class="reminder-type">
                                            <div class="type-icon passport">
                                                <i class="fas fa-passport"></i>
                                            </div>
                                            <span>جواز السفر</span>
                                        </div>
                                    </td>
                                    <td>انتهاء صلاحية جواز السفر</td>
                                    <td>15 أكتوبر 2023</td>
                                    <td><span class="reminder-status status-upcoming">قريب</span></td>
                                </tr>
                                <tr>
                                    <td>
                                        <div class="reminder-type">
                                            <div class="type-icon id">
                                                <i class="fas fa-id-card"></i>
                                            </div>
                                            <span>الهوية الوطنية</span>
                                        </div>
                                    </td>
                                    <td>انتهاء صلاحية الهوية الوطنية</td>
                                    <td>5 نوفمبر 2023</td>
                                    <td><span class="reminder-status status-upcoming">قريب</span></td>
                                </tr>
                                <tr>
                                    <td>
                                        <div class="reminder-type">
                                            <div class="type-icon hospital">
                                                <i class="fas fa-hospital"></i>
                                            </div>
                                            <span>موعد طبي</span>
                                        </div>
                                    </td>
                                    <td>موعد مع د. أحمد في مستشفى الملك فهد</td>
                                    <td>20 سبتمبر 2023</td>
                                    <td><span class="reminder-status status-urgent">عاجل</span></td>
                                </tr>
                                <tr>
                                    <td>
                                        <div class="reminder-type">
                                            <div class="type-icon fine">
                                                <i class="fas fa-car"></i>
                                            </div>
                                            <span>مخالفة مرورية</span>
                                        </div>
                                    </td>
                                    <td>سداد مخالفة مرورية في الرياض</td>
                                    <td>30 سبتمبر 2023</td>
                                    <td><span class="reminder-status status-urgent">عاجل</span></td>
                                </tr>
                                <tr>
                                    <td>
                                        <div class="reminder-type">
                                            <div class="type-icon id">
                                                <i class="fas fa-id-card"></i>
                                            </div>
                                            <span>رخصة القيادة</span>
                                        </div>
                                    </td>
                                    <td>تجديد رخصة القيادة</td>
                                    <td>15 ديسمبر 2023</td>
                                    <td><span class="reminder-status status-upcoming">قريب</span></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </section>
                
                <!-- الخدمات السريعة -->
                <section class="quick-services">
                    <div class="section-title">
                        <h2>الخدمات السريعة</h2>
                    </div>
                    
                    <div class="services-grid">
                        <div class="service-card">
                            <div class="service-icon">
                                <i class="fas fa-user-circle"></i>
                            </div>
                            <h3>خدماتي</h3>
                            <p>الخدمات الشخصية والمستندات</p>
                        </div>
                        
                        <div class="service-card">
                            <div class="service-icon">
                                <i class="fas fa-car"></i>
                            </div>
                            <h3>المركبات</h3>
                            <p>تراخيص ومخالفات المركبات</p>
                        </div>
                        
                        <div class="service-card">
                            <div class="service-icon">
                                <i class="fas fa-users"></i>
                            </div>
                            <h3>أفراد الأسرة</h3>
                            <p>إدارة أفراد الأسرة والتبعيات</p>
                        </div>
                        
                        <div class="service-card">
                            <div class="service-icon">
                                <i class="fas fa-briefcase"></i>
                            </div>
                            <h3>العمالة</h3>
                            <p>إدارة العمالة المنزلية</p>
                        </div>
                    </div>
                    
                    <!-- خدمات أخرى -->
                    <div class="other-services">
                        <div class="section-title">
                            <h3>خدمات أخرى</h3>
                        </div>
                        
                        <div class="other-services-grid">
                            <div class="other-service">
                                <div class="other-service-icon">
                                    <i class="fas fa-calendar-check"></i>
                                </div>
                                <span>المواعيد</span>
                            </div>
                            
                            <div class="other-service">
                                <div class="other-service-icon">
                                    <i class="fas fa-file-contract"></i>
                                </div>
                                <span>العقود</span>
                            </div>
                            
                            <div class="other-service">
                                <div class="other-service-icon">
                                    <i class="fas fa-home"></i>
                                </div>
                                <span>العقارات</span>
                            </div>
                            
                            <div class="other-service">
                                <div class="other-service-icon">
                                    <i class="fas fa-graduation-cap"></i>
                                </div>
                                <span>التعليم</span>
                            </div>
                        </div>
                    </div>
                </section>
            </div>
        </main>
    </div>
    
    <!-- التذييل -->
    <footer class="footer">
        <p>جميع الحقوق محفوظة © 2023 - بوابة أبشر الإلكترونية - وزارة الداخلية - المملكة العربية السعودية</p>
        <p>للدعم الفني: 199099 | البريد الإلكتروني: support@absher.sa</p>
        <p style="margin-top: 10px; font-size: 0.9rem; opacity: 0.9;">تم تصميم هذا الموقع بشكل خاص لتسهيل الاستخدام لكبار السن</p>
    </footer>
    
    <!-- زر الشات العائم -->
    <div class="chatbot-floating-btn" id="floatingChatBtn">
        <i class="fas fa-robot"></i>
    </div>
    
    <!-- نافذة الشات العائمة -->
    <div class="chatbot-window" id="chatbotWindow">
        <div class="chatbot-window-header">
            <div style="display: flex; align-items: center; gap: 15px;">
                <div style="width: 45px; height: 45px; border-radius: 50%; background-color: white; display: flex; align-items: center; justify-content: center; color: #0066cc; font-size: 1.3rem;">
                    <i class="fas fa-robot"></i>
                </div>
                <div>
                    <h3 style="font-size: 1.2rem;">مساعد أبشر الذكي</h3>
                    <div style="display: flex; align-items: center; gap: 8px; font-size: 0.9rem;">
                        <span style="width: 10px; height: 10px; border-radius: 50%; background-color: #4caf50;"></span>
                        <span>متصل الآن</span>
                    </div>
                </div>
            </div>
            <button class="close-chat" id="closeChatBtn">
                <i class="fas fa-times"></i>
            </button>
        </div>
        <div class="chatbot-window-messages" id="windowMessages">
            <!-- الرسائل ستظهر هنا -->
        </div>
        <div class="chatbot-window-input">
            <input type="text" id="windowInput" placeholder="اكتب رسالتك هنا...">
            <button class="chat-send-btn" id="windowSendBtn">
                <i class="fas fa-paper-plane"></i>
            </button>
        </div>
    </div>
    
    <script>
        // إضافة تفاعل للعناصر
        document.addEventListener('DOMContentLoaded', function() {
            // تفعيل النقر على عناصر التنقل
            const navItems = document.querySelectorAll('.nav-item');
            navItems.forEach(item => {
                item.addEventListener('click', function() {
                    navItems.forEach(nav => nav.classList.remove('active'));
                    this.classList.add('active');
                });
            });
            
            // تفعيل النقر على الخدمات السريعة
            const serviceCards = document.querySelectorAll('.service-card, .other-service, .center-icon-item');
            serviceCards.forEach(card => {
                card.addEventListener('click', function() {
                    // إضافة تأثير مؤقت
                    this.style.transform = 'scale(0.98)';
                    setTimeout(() => {
                        this.style.transform = '';
                        alert('سيتم توجيهك إلى صفحة الخدمة قريباً');
                    }, 200);
                });
            });
            
            // تفعيل النقر على بطاقات التوصيات
            const recommendationCards = document.querySelectorAll('.recommendation-card');
            recommendationCards.forEach(card => {
                card.addEventListener('click', function() {
                    // إضافة تأثير مؤقت
                    this.style.boxShadow = '0 2px 8px rgba(0, 100, 0, 0.2)';
                    setTimeout(() => {
                        this.style.boxShadow = '';
                        alert('سيتم توجيهك إلى خدمة التوصية');
                    }, 200);
                });
            });
            
            // تفعيل النقر على صورة المستخدم
            const userProfile = document.querySelector('.user-profile');
            userProfile.addEventListener('click', function() {
                this.style.opacity = '0.8';
                setTimeout(() => {
                    this.style.opacity = '1';
                    alert('سيتم فتح الملف الشخصي');
                }, 200);
            });
            
            // إضافة تأثيرات للجدول
            const tableRows = document.querySelectorAll('.reminders-table tbody tr');
            tableRows.forEach(row => {
                row.addEventListener('mouseenter', function() {
                    this.style.backgroundColor = '#f0f9f0';
                });
                
                row.addEventListener('mouseleave', function() {
                    this.style.backgroundColor = '';
                });
            });
            
            // قائمة الخدمات الحكومية المنسدلة
            const servicesDropdownBtn = document.getElementById('servicesDropdownBtn');
            const servicesDropdown = document.getElementById('servicesDropdown');
            
            if (servicesDropdownBtn && servicesDropdown) {
                servicesDropdownBtn.addEventListener('click', function(e) {
                    e.stopPropagation();
                    servicesDropdown.classList.toggle('active');
                });
                
                // إغلاق القائمة عند النقر خارجها
                document.addEventListener('click', function(event) {
                    if (!servicesDropdownBtn.contains(event.target) && !servicesDropdown.contains(event.target)) {
                        servicesDropdown.classList.remove('active');
                    }
                });
                
                // تفعيل عناصر القائمة المنسدلة
                const serviceDropdownItems = document.querySelectorAll('.service-dropdown-item');
                serviceDropdownItems.forEach(item => {
                    item.addEventListener('click', function() {
                        servicesDropdown.classList.remove('active');
                        alert('سيتم توجيهك إلى خدمة: ' + this.querySelector('h4').textContent);
                    });
                });
            }
            
            // منع إغلاق القائمة عند النقر داخلها
            if (servicesDropdown) {
                servicesDropdown.addEventListener('click', function(e) {
                    e.stopPropagation();
                });
            }
            
            // أدوات إمكانية الوصول لكبار السن
            const seniorAccessBar = document.getElementById('seniorAccessBar');
            const toggleAccessBtn = document.getElementById('toggleAccessBtn');
            const zoomInBtn = document.getElementById('zoomInBtn');
            const zoomOutBtn = document.getElementById('zoomOutBtn');
            const highContrastBtn = document.getElementById('highContrastBtn');
            const simpleModeBtn = document.getElementById('simpleModeBtn');
            const readAloudBtn = document.getElementById('readAloudBtn');
            const dyslexiaFontBtn = document.getElementById('dyslexiaFontBtn');
            const cursorHighlightBtn = document.getElementById('cursorHighlightBtn');
            const reduceMotionBtn = document.getElementById('reduceMotionBtn');
            const showHelpBtn = document.getElementById('showHelpBtn');
            const voiceGuideBtn = document.getElementById('voiceGuideBtn');
            const emergencyCallBtn = document.getElementById('emergencyCallBtn');
            const floatingHelp = document.getElementById('floatingHelp');
            const closeHelpBtn = document.getElementById('closeHelpBtn');
            const scrollToTopBtn = document.getElementById('scrollToTopBtn');
            const readingGuide = document.getElementById('readingGuide');
            const audioNotification = document.getElementById('audioNotification');
            const closeAudioBtn = document.getElementById('closeAudioBtn');
            const audioMessage = document.getElementById('audioMessage');
            
            let currentZoomLevel = 1;
            let isHighContrast = false;
            let isSimpleMode = false;
            let isReadAloud = false;
            let isDyslexiaFont = false;
            let isCursorHighlight = false;
            let isReducedMotion = false;
            let isAccessBarVisible = true;
            let isReadingGuideActive = false;
            
            // حفظ الإعدادات في التخزين المحلي
            function saveSettings() {
                const settings = {
                    zoomLevel: currentZoomLevel,
                    highContrast: isHighContrast,
                    simpleMode: isSimpleMode,
                    readAloud: isReadAloud,
                    dyslexiaFont: isDyslexiaFont,
                    cursorHighlight: isCursorHighlight,
                    reducedMotion: isReducedMotion
                };
                localStorage.setItem('seniorAccessSettings', JSON.stringify(settings));
                showAudioNotification('تم حفظ إعداداتك بنجاح');
            }
            
            // تحميل الإعدادات من التخزين المحلي
            function loadSettings() {
                const savedSettings = localStorage.getItem('seniorAccessSettings');
                if (savedSettings) {
                    const settings = JSON.parse(savedSettings);
                    currentZoomLevel = settings.zoomLevel || 1;
                    isHighContrast = settings.highContrast || false;
                    isSimpleMode = settings.simpleMode || false;
                    isReadAloud = settings.readAloud || false;
                    isDyslexiaFont = settings.dyslexiaFont || false;
                    isCursorHighlight = settings.cursorHighlight || false;
                    isReducedMotion = settings.reducedMotion || false;
                    
                    // تطبيق الإعدادات المحملة
                    updateAccessibilityFeatures();
                    updateAccessButtons();
                }
            }
            
            // إعادة التعيين
            function resetSettings() {
                currentZoomLevel = 1;
                isHighContrast = false;
                isSimpleMode = false;
                isReadAloud = false;
                isDyslexiaFont = false;
                isCursorHighlight = false;
                isReducedMotion = false;
                
                updateAccessibilityFeatures();
                updateAccessButtons();
                localStorage.removeItem('seniorAccessSettings');
                showAudioNotification('تم إعادة الإعدادات إلى الوضع الافتراضي');
            }
            
            // تحديث أزرار التحكم
            function updateAccessButtons() {
                highContrastBtn.classList.toggle('active', isHighContrast);
                simpleModeBtn.classList.toggle('active', isSimpleMode);
                readAloudBtn.classList.toggle('active', isReadAloud);
                dyslexiaFontBtn.classList.toggle('active', isDyslexiaFont);
                cursorHighlightBtn.classList.toggle('active', isCursorHighlight);
                reduceMotionBtn.classList.toggle('active', isReducedMotion);
            }
            
            // تحديث ميزات إمكانية الوصول
            function updateAccessibilityFeatures() {
                // تكبير/تصغير النص
                if (currentZoomLevel > 1) {
                    document.body.classList.add('large-text-mode');
                } else {
                    document.body.classList.remove('large-text-mode');
                }
                
                // التباين العالي
                if (isHighContrast) {
                    document.body.classList.add('high-contrast');
                } else {
                    document.body.classList.remove('high-contrast');
                }
                
                // الوضع البسيط
                if (isSimpleMode) {
                    document.body.classList.add('simple-mode');
                } else {
                    document.body.classList.remove('simple-mode');
                }
                
                // القراءة بصوت عالٍ
                if (isReadAloud) {
                    document.body.classList.add('read-aloud-mode');
                    if (!isReadingGuideActive) {
                        readingGuide.classList.add('active');
                        isReadingGuideActive = true;
                    }
                } else {
                    document.body.classList.remove('read-aloud-mode');
                    readingGuide.classList.remove('active');
                    isReadingGuideActive = false;
                }
                
                // خط الديسلكسيا
                if (isDyslexiaFont) {
                    document.body.classList.add('dyslexia-font');
                } else {
                    document.body.classList.remove('dyslexia-font');
                }
                
                // تسليط الضوء على المؤشر
                if (isCursorHighlight) {
                    document.body.classList.add('cursor-highlight');
                } else {
                    document.body.classList.remove('cursor-highlight');
                }
                
                // تقليل الحركة
                if (isReducedMotion) {
                    document.body.classList.add('reduced-motion');
                } else {
                    document.body.classList.remove('reduced-motion');
                }
            }
            
            // إظهار إشعار صوتي
            function showAudioNotification(message) {
                audioMessage.textContent = message;
                audioNotification.classList.add('active');
                
                // إخفاء الإشعار تلقائياً بعد 5 ثواني
                setTimeout(() => {
                    audioNotification.classList.remove('active');
                }, 5000);
            }
            
            // تكبير النص
            zoomInBtn.addEventListener('click', function() {
                if (currentZoomLevel < 1.5) {
                    currentZoomLevel += 0.1;
                    updateAccessibilityFeatures();
                    showAudioNotification('تم تكبير النص. الحجم الحالي: ' + Math.round(currentZoomLevel * 100) + '%');
                } else {
                    showAudioNotification('الحد الأقصى للتكبير هو 150%');
                }
            });
            
            // تصغير النص
            zoomOutBtn.addEventListener('click', function() {
                if (currentZoomLevel > 0.8) {
                    currentZoomLevel -= 0.1;
                    updateAccessibilityFeatures();
                    showAudioNotification('تم تصغير النص. الحجم الحالي: ' + Math.round(currentZoomLevel * 100) + '%');
                } else {
                    showAudioNotification('الحد الأدنى للتصغير هو 80%');
                }
            });
            
            // التباين العالي
            highContrastBtn.addEventListener('click', function() {
                isHighContrast = !isHighContrast;
                updateAccessibilityFeatures();
                updateAccessButtons();
                showAudioNotification(isHighContrast ? 'تم تفعيل وضع التباين العالي' : 'تم إلغاء وضع التباين العالي');
            });
            
            // الوضع البسيط
            simpleModeBtn.addEventListener('click', function() {
                isSimpleMode = !isSimpleMode;
                updateAccessibilityFeatures();
                updateAccessButtons();
                showAudioNotification(isSimpleMode ? 'تم تفعيل الوضع البسيط' : 'تم إلغاء الوضع البسيط');
            });
            
            // القراءة بصوت عالٍ
            readAloudBtn.addEventListener('click', function() {
                isReadAloud = !isReadAloud;
                updateAccessibilityFeatures();
                updateAccessButtons();
                showAudioNotification(isReadAloud ? 'تم تفعيل القراءة بصوت عالٍ. انقر على أي نص لسماعه' : 'تم إلغاء القراءة بصوت عالٍ');
                
                // إضافة مستمعات الأحداث للقراءة
                if (isReadAloud) {
                    document.addEventListener('click', handleReadAloudClick);
                } else {
                    document.removeEventListener('click', handleReadAloudClick);
                }
            });
            
            // دالة القراءة بصوت عالٍ
            function handleReadAloudClick(event) {
                const element = event.target;
                if (element.textContent && element.textContent.trim().length > 0) {
                    showAudioNotification('جاري قراءة النص: ' + element.textContent.substring(0, 50) + '...');
                }
            }
            
            // خط الديسلكسيا
            dyslexiaFontBtn.addEventListener('click', function() {
                isDyslexiaFont = !isDyslexiaFont;
                updateAccessibilityFeatures();
                updateAccessButtons();
                showAudioNotification(isDyslexiaFont ? 'تم تفعيل الخط الخاص بالديسلكسيا' : 'تم إلغاء الخط الخاص بالديسلكسيا');
            });
            
            // تسليط الضوء على المؤشر
            cursorHighlightBtn.addEventListener('click', function() {
                isCursorHighlight = !isCursorHighlight;
                updateAccessibilityFeatures();
                updateAccessButtons();
                showAudioNotification(isCursorHighlight ? 'تم تفعيل تسليط الضوء على المؤشر' : 'تم إلغاء تسليط الضوء على المؤشر');
            });
            
            // تقليل الحركة
            reduceMotionBtn.addEventListener('click', function() {
                isReducedMotion = !isReducedMotion;
                updateAccessibilityFeatures();
                updateAccessButtons();
                showAudioNotification(isReducedMotion ? 'تم تفعيل تقليل الحركة' : 'تم إلغاء تقليل الحركة');
            });
            
            // إظهار/إخفاء شريط الأدوات
            toggleAccessBtn.addEventListener('click', function() {
                isAccessBarVisible = !isAccessBarVisible;
                if (isAccessBarVisible) {
                    seniorAccessBar.style.display = 'flex';
                    showAudioNotification('تم إظهار أدوات الوصول');
                } else {
                    seniorAccessBar.style.display = 'none';
                    showAudioNotification('تم إخفاء أدوات الوصول');
                }
            });
            
            // إظهار نافذة المساعدة
            showHelpBtn.addEventListener('click', function() {
                floatingHelp.classList.add('active');
            });
            
            // إغلاق نافذة المساعدة
            closeHelpBtn.addEventListener('click', function() {
                floatingHelp.classList.remove('active');
            });
            
            // دليل صوتي
            voiceGuideBtn.addEventListener('click', function() {
                showAudioNotification('مرحباً بك في بوابة أبشر. أنا الدليل الصوتي. يمكنني مساعدتك في التنقل بين الخدمات. انقر على أي عنصر لمعرفة المزيد عنه.');
            });
            
            // اتصال طوارئ
            emergencyCallBtn.addEventListener('click', function() {
                if (confirm('هل تريد الاتصال بدعم كبار السن على الرقم 199099؟')) {
                    showAudioNotification('جاري الاتصال بالدعم الفني... يمكنك التحدث مع ممثل الدعم الآن');
                    // في تطبيق حقيقي، هنا سيتم تنفيذ اتصال هاتفي أو فتح نافذة دردشة
                }
            });
            
            // خيارات المساعدة
            const helpOptions = document.querySelectorAll('.help-option');
            helpOptions.forEach(option => {
                option.addEventListener('click', function() {
                    const helpType = this.dataset.help;
                    let message = '';
                    
                    switch(helpType) {
                        case 'login-help':
                            message = 'لتسجيل الدخول: 1. أدخل رقم الهوية 2. أدخل كلمة المرور 3. انقر على تسجيل الدخول';
                            break;
                        case 'renew-id-help':
                            message = 'لتجديد الهوية: 1. اختر خدماتي 2. اختر تجديد الهوية 3. اتبع التعليمات';
                            break;
                        case 'pay-fine-help':
                            message = 'لدفع مخالفة: 1. اختر المركبات 2. اختر المخالفات 3. اختر المخالفات المراد دفعها';
                            break;
                        case 'video-call-help':
                            message = 'لمكالمة فيديو: سنقوم بتوصيلك بممثل الدعم عبر الفيديو خلال دقيقتين';
                            break;
                        case 'home-visit-help':
                            message = 'لطلب زيارة منزلية: سيأتي مختص لمساعدتك في المنزل خلال 24-48 ساعة';
                            break;
                        case 'print-help':
                            message = 'لطباعة مستند: انقر على زر الطباعة في أعلى الصفحة أو اتصل بالدعم للمساعدة';
                            break;
                        default:
                            message = 'سيتم توجيهك إلى صفحة المساعدة المناسبة';
                    }
                    
                    showAudioNotification(message);
                    floatingHelp.classList.remove('active');
                });
            });
            
            // زر حفظ الإعدادات
            document.getElementById('saveSettingsBtn').addEventListener('click', function() {
                saveSettings();
                floatingHelp.classList.remove('active');
            });
            
            // زر إعادة التعيين
            document.getElementById('resetSettingsBtn').addEventListener('click', function() {
                if (confirm('هل أنت متأكد من إعادة جميع الإعدادات إلى الوضع الافتراضي؟')) {
                    resetSettings();
                    floatingHelp.classList.remove('active');
                }
            });
            
            // زر التمرير للأعلى
            scrollToTopBtn.addEventListener('click', function() {
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });
            
            // إظهار زر التمرير للأعلى عند التمرير
            window.addEventListener('scroll', function() {
                if (window.scrollY > 300) {
                    scrollToTopBtn.classList.add('active');
                } else {
                    scrollToTopBtn.classList.remove('active');
                }
                
                // تحديث مؤشر القراءة
                if (isReadingGuideActive) {
                    const scrollPercent = (window.scrollY / (document.documentElement.scrollHeight - window.innerHeight)) * 100;
                    readingGuide.style.width = scrollPercent + '%';
                }
            });
            
            // إغلاق الإشعار الصوتي
            closeAudioBtn.addEventListener('click', function() {
                audioNotification.classList.remove('active');
            });
            
            // إغلاق النوافذ عند النقر خارجها
            document.addEventListener('click', function(event) {
                // إغلاق نافذة المساعدة
                if (!floatingHelp.contains(event.target) && !showHelpBtn.contains(event.target) && floatingHelp.classList.contains('active')) {
                    floatingHelp.classList.remove('active');
                }
            });
            
            // تحميل الإعدادات المحفوظة عند بدء التشغيل
            loadSettings();
        });
        
        // كود JavaScript للشات بوت
        document.addEventListener('DOMContentLoaded', function() {
            const floatingChatBtn = document.getElementById('floatingChatBtn');
            const chatbotWindow = document.getElementById('chatbotWindow');
            const closeChatBtn = document.getElementById('closeChatBtn');
            const windowMessages = document.getElementById('windowMessages');
            const windowInput = document.getElementById('windowInput');
            const windowSendBtn = document.getElementById('windowSendBtn');
            
            // ردود الشات بوت (مخصصة لكبار السن)
            const responses = {
                "مرحبا": "مرحباً بك في خدمة مساعد أبشر الذكي! أنا هنا لمساعدتك. يمكنك سؤالي عن أي خدمة تحتاجها.",
                "مساعدة": "يمكنني مساعدتك في:\n1. تجديد الهوية الوطنية\n2. تجديد جواز السفر\n3. المخالفات المرورية\n4. حجز المواعيد\n5. الدعم الفني\nما الذي تحتاج مساعدة فيه؟",
                "تجديد هوية": "لتجديد الهوية الوطنية:\n1. سجل دخول إلى حساب أبشر\n2. اختر 'الهوية الوطنية' من الخدمات\n3. اتبع التعليمات لملء النموذج\n4. سدد الرسوم عبر سداد\n5. ستصل الهوية خلال أسبوع\nهل تحتاج مساعدة في أي خطوة؟",
                "تجديد جواز": "لتجديد جواز السفر:\n1. سجل دخول إلى حساب أبشر\n2. اختر 'تجديد جواز السفر'\n3. ارفع صورة شخصية حديثة\n4. سدد الرسوم (600 ريال)\n5. استلم الجواز من أقرب مركز جوازات\nهل تحتاج مساعدة في أي خطوة؟",
                "مخالفات": "للاستعلام عن المخالفات:\n1. سجل دخول إلى حساب أبشر\n2. اختر 'خدمات المرور'\n3. اختر 'الاستعلام عن المخالفات'\n4. ستظهر جميع المخالفات\n5. يمكنك دفعها مباشرة عبر النظام\nهل تحتاج مساعدة في أي خطوة؟",
                "موعد": "لحجز موعد:\n1. سجل دخول إلى حساب أبشر\n2. اختر 'حجز موعد'\n3. اختر الجهة الحكومية\n4. اختر التاريخ والوقت\n5. تأكيد الحجز وسيصلك تأكيد عبر الجوال\nهل تحتاج مساعدة في أي خطوة؟",
                "نسيت كلمة المرور": "إذا نسيت كلمة المرور:\n1. اضغط على 'نسيت كلمة المرور'\n2. أدخل رقم الهوية\n3. أدخل رقم الجوال المسجل\n4. ستصل رسالة برابط إعادة تعيين\n5. أنشئ كلمة مرور جديدة\nهل تحتاج مساعدة في أي خطوة؟",
                "الدعم الفني": "للتواصل مع الدعم الفني:\n- هاتف: 199099 (24 ساعة)\n- البريد الإلكتروني: support@absher.sa\n- الدردشة: من خلال هذه النافذة\n- زيارة منزلية: يمكن طلبها من خلال مركز المساعدة\nكيف يمكنني مساعدتك أكثر؟",
                "شكرا": "العفو! يسرني مساعدتك. إذا كان لديك أي استفسار آخر، فلا تتردد في السؤال. يومك سعيد!",
                "مع السلامة": "مع السلامة! شكراً لاستخدامك خدمة أبشر. نتمنى لك يوماً سعيداً."
            };
            
            // فتح وإغلاق نافذة الشات
            floatingChatBtn.addEventListener('click', () => {
                chatbotWindow.classList.toggle('active');
                windowInput.focus();
            });
            
            closeChatBtn.addEventListener('click', () => {
                chatbotWindow.classList.remove('active');
            });
            
            // إضافة رسالة
            function addMessage(text, isUser = false) {
                const messageDiv = document.createElement('div');
                messageDiv.className = `chat-message ${isUser ? 'user' : 'bot'}`;
                
                // استبدال الفواصل بنقاط السطر الجديد
                const formattedText = text.replace(/\n/g, '<br>');
                
                messageDiv.innerHTML = `
                    <div class="chat-message-content">
                        <p>${formattedText}</p>
                    </div>
                `;
                
                windowMessages.appendChild(messageDiv);
                windowMessages.scrollTop = windowMessages.scrollHeight;
            }
            
            // معالجة إرسال الرسالة
            function handleSend() {
                const message = windowInput.value.trim();
                if (!message) return;
                
                addMessage(message, true);
                windowInput.value = '';
                
                // مؤشر الكتابة
                const typingDiv = document.createElement('div');
                typingDiv.className = 'typing-indicator';
                typingDiv.innerHTML = `<div class="typing-dot"></div><div class="typing-dot"></div><div class="typing-dot"></div>`;
                windowMessages.appendChild(typingDiv);
                windowMessages.scrollTop = windowMessages.scrollHeight;
                
                // البحث عن رد
                setTimeout(() => {
                    typingDiv.remove();
                    
                    let response = "عذراً، لم أفهم سؤالك. يمكنك كتابة 'مساعدة' لرؤية الخيارات المتاحة، أو الاتصال بالدعم الفني على الرقم 199099.";
                    for (const [key, value] of Object.entries(responses)) {
                        if (message.includes(key) || key.includes(message)) {
                            response = value;
                            break;
                        }
                    }
                    
                    addMessage(response, false);
                }, 1000);
            }
            
            // إرسال الرسالة
            windowSendBtn.addEventListener('click', handleSend);
            windowInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') handleSend();
            });
            
            // رسالة ترحيبية
            if (windowMessages.children.length === 0) {
                setTimeout(() => {
                    addMessage("مرحباً! أنا مساعد أبشر الذكي. كيف يمكنني مساعدتك اليوم؟", false);
                }, 500);
                
                setTimeout(() => {
                    addMessage("يمكنني مساعدتك في:\n• تجديد الهوية الوطنية\n• تجديد جواز السفر\n• المخالفات المرورية\n• حجز المواعيد\n• الدعم الفني\nما الذي تحتاج مساعدة فيه؟", false);
                }, 1500);
            }
            
            // إغلاق النافذة عند النقر خارجها
            document.addEventListener('click', (e) => {
                if (!chatbotWindow.contains(e.target) && !floatingChatBtn.contains(e.target) && chatbotWindow.classList.contains('active')) {
                    chatbotWindow.classList.remove('active');
                }
            });
        });
    </script>
</body>
</html>
