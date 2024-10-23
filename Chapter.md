<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Software Requirements Specification for LaunchPad</title>
</head>
<body>

    <h1>Software Requirements Specification for LaunchPad: A Crowd Funding Web Application</h1>

    <h3>Prepared by:</h3>
    <ul>
        <li>Shahriar Ratul (2111514642)</li>
        <li>Dipanwita Mallick (2011646642)</li>
        <li>Arin Paul Niloy (2211902042)</li>
        <li>Sirazam Munira (2021562642)</li>
    </ul>

    <p><strong>CSE327</strong><br>
       North South University<br>
       Dhaka, 30, September 2024
    </p>

    <hr>

    <h2>Contents</h2>
    <ol>
        <li><a href="#introduction">Introduction</a></li>
        <ol>
            <li><a href="#purpose">Purpose</a></li>
            <li><a href="#intended-audience">Intended Audience</a></li>
            <li><a href="#intended-use">Intended Use</a></li>
            <li><a href="#product-scope">Product Scope</a></li>
            <li><a href="#risk-definition">Risk Definition</a></li>
        </ol>
        <li><a href="#overall-description">Overall Description</a></li>
        <ol>
            <li><a href="#user-classes-and-characteristics">User Classes and Characteristics</a></li>
            <li><a href="#user-needs">User Needs</a></li>
            <li><a href="#operating-environment">Operating Environment</a></li>
            <li><a href="#constraints">Constraints</a></li>
            <li><a href="#assumptions">Assumptions</a></li>
        </ol>
        <li><a href="#requirements">Requirements</a></li>
        <ol>
            <li><a href="#functional-requirements">Functional Requirements</a></li>
            <ol>
                <li><a href="#user-registration-and-authentication">User Registration and Authentication</a></li>
                <li><a href="#project-creation">Project Creation</a></li>
                <li><a href="#project-management">Project Management</a></li>
                <li><a href="#pledge-management">Pledge Management</a></li>
                <li><a href="#user-interaction">User Interaction</a></li>
                <li><a href="#admin-dashboard">Admin Dashboard</a></li>
                <li><a href="#analytics-and-reporting">Analytics and Reporting</a></li>
            </ol>
            <li><a href="#non-functional-requirements">Non-Functional Requirements</a></li>
            <ol>
                <li><a href="#performance">Performance</a></li>
                <li><a href="#scalability">Scalability</a></li>
                <li><a href="#security">Security</a></li>
                <li><a href="#usability">Usability</a></li>
                <li><a href="#maintainability">Maintainability</a></li>
                <li><a href="#compliance">Compliance</a></li>
            </ol>
        </ol>
        <li><a href="#appendices">Appendices</a></li>
    </ol>

    <h2 id="introduction">1. Introduction</h2>
    <p>LaunchPad is an innovative crowdfunding platform designed to connect creators with potential backers, providing a user-friendly space to bring ideas to life. In an era where funding for creative projects can be challenging to secure, LaunchPad aims to empower individuals and organizations by facilitating direct access to financial support from interested supporters.</p>

    <p>Built using the MERN stack—MongoDB, Express.js, React, and Node.js—LaunchPad will offer a robust and scalable platform to manage diverse projects, from artistic endeavors to entrepreneurial ventures. The platform will provide creators with tools to effectively showcase their ideas and engage with backers, while ensuring a transparent and secure environment for funding.</p>

    <p>By fostering a vibrant community of creators and supporters, LaunchPad seeks to transform the crowdfunding landscape, making it accessible and rewarding for all. This document outlines the requirements and specifications necessary to realize this vision.</p>

    <h3 id="purpose">1.1 Purpose</h3>
    <p>LaunchPad aims to facilitate the process of raising funds for creative, entrepreneurial, and social projects by connecting creators with potential backers. It will allow creators to post project ideas and set funding goals, while backers will be able to pledge financial support.</p>

    <h3 id="intended-audience">1.2 Intended Audience</h3>
    <p>This document is intended for the following key audiences:</p>
    <ul>
        <li>Developers: Responsible for designing and implementing the system in accordance with the detailed requirements outlined herein.</li>
        <li>Project Managers: Tasked with overseeing and monitoring the project’s development, ensuring alignment with the defined scope and timeline.</li>
        <li>Stakeholders (Business Owners, Investors, etc.): Aimed at providing insights into how the system will fulfill business needs and drive value creation.</li>
        <li>Quality Assurance (QA) Teams: Charged with defining test cases and ensuring that the final product meets all specified requirements and quality standards.</li>
    </ul>

    <h3 id="intended-use">1.3 Intended Use</h3>
    <p>LaunchPad will be utilized by the following user groups:</p>
    <ul>
        <li><strong>Project Creators:</strong> Users or organizations seeking to raise funds for their projects. Creators will be able to create campaigns, set funding goals, offer rewards to backers, and provide updates on the project’s progress. They will also have access to metrics regarding their campaign’s performance and manage received funds once a project is successfully funded.</li>
        <li><strong>Backers:</strong> Individuals or organizations interested in supporting projects. Backers will browse campaigns, pledge funds, and select rewards based on their pledge level. They will also be able to track the progress of the projects they have supported and interact with creators through comments and updates.</li>
        <li><strong>Administrators:</strong> Platform administrators responsible for monitoring the system, reviewing project submissions, managing user accounts, and ensuring compliance with the platform’s policies. They will have access to tools for resolving disputes, handling reports of misconduct, and managing payments.</li>
    </ul>

    <h3 id="product-scope">1.4 Product Scope</h3>
    <p>LaunchPad is designed as a comprehensive crowdfunding platform that connects creators seeking funding with backers interested in supporting projects. The platform will offer a variety of features, including:</p>
    <ul>
        <li><strong>Project Creation:</strong> Users can easily create and submit projects, including detailed descriptions, funding goals, timelines, and reward tiers for backers.</li>
        <li><strong>Pledge Management:</strong> Backers can browse through various projects, pledge funds, and choose rewards based on their contribution levels.</li>
        <li><strong>All-or-Nothing Funding Model:</strong> Projects will only receive funds if they meet or exceed their funding goals by the campaign’s end date, ensuring a commitment to project feasibility.</li>
        <li><strong>User Authentication:</strong> Secure registration and login processes for creators and backers, ensuring data protection and privacy.</li>
        <li><strong>Payment Integration:</strong> The platform will support various payment methods for seamless transactions, including local and international options.</li>
        <li><strong>Project Updates and Communication:</strong> Creators can keep backers informed through updates, and backers can interact with creators through comments.</li>
        <li><strong>Analytics and Reporting:</strong> Creators will have access to insights about their projects, including funding progress and backer demographics.</li>
        <li><strong>Search and Filter Options:</strong> Users can easily find projects of interest through categories, tags, and search functionality.</li>
        <li><strong>Mobile Responsiveness:</strong> The platform will be optimized for mobile devices to enhance accessibility for all users.</li>
    </ul>

    <h3 id="risk-definition">1.5 Risk Definition</h3>
    <p>The following key risks have been identified for LaunchPad:</p>
    <ul>
        <li><strong>Legal Risks:</strong> Compliance with crowdfunding regulations to avoid legal repercussions.</li>
        <li><strong>Payment Processing Risks:</strong> Ensuring secure and reliable transactions to protect both creators and backers.</li>
        <li><strong>Security Risks:</strong> Protecting user data and preventing fraud to maintain trust in the platform.</li>
        <li><strong>Market Risks:</strong> Attracting enough users to sustain the platform’s growth and viability.</li>
        <li><strong>Operational Risks:</strong> Maintaining performance and reliability during periods of high user traffic to ensure a seamless user experience.</li>
    </ul>

    <!-- Add the rest of the content following a similar structure as per your document -->

</body>
</html
