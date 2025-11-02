<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Policyholder Protection Network (PPN) - SIU Claims Rights</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f9fb;
        }
        .header-bg {
            background-color: #1f2937; /* Dark Gray/Slate for Trust */
        }
        .accent-color {
            color: #10b981; /* Emerald Green for Action/Relief */
        }
        .bg-accent {
            background-color: #10b981;
        }
        .border-accent {
            border-color: #10b981;
        }
        .shadow-trust {
            box-shadow: 0 10px 15px -3px rgba(16, 185, 129, 0.1), 0 4px 6px -2px rgba(16, 185, 129, 0.05);
        }
        .tab-button.active {
            background-color: #ffffff;
            color: #10b981;
            border-bottom: 3px solid #10b981;
        }
        .tab-button {
            transition: all 0.3s ease;
        }
    </style>
</head>
<body class="antialiased">

    <!-- Header & Navigation -->
    <header class="header-bg text-white shadow-xl sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex justify-between items-center">
            <h1 class="text-2xl font-extrabold flex items-center">
                <svg class="w-7 h-7 mr-2 accent-color" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.007 12.007 0 002.944 12c.047 1.565.313 3.102.793 4.582A12.001 12.001 0 0012 21.056c1.565-.047 3.102-.313 4.582-.793a12.001 12.001 0 003.04-8.618V6.002z"></path></svg>
                PPN - Policyholder Protection Network
            </h1>
            <nav class="hidden md:flex space-x-6 font-medium text-gray-300">
                <a href="#toolkit" class="hover:accent-color transition duration-150">SIU Toolkit</a>
                <a href="#advocacy" class="hover:accent-color transition duration-150">Advocacy</a>
                <a href="#contact" class="px-5 py-2 bg-accent text-white rounded-full hover:bg-emerald-600 transition duration-150 shadow-lg">Get Help Now</a>
            </nav>
            <!-- Mobile Menu Button (Hamburger) -->
            <button class="md:hidden text-gray-300 focus:outline-none" onclick="document.getElementById('mobile-menu').classList.toggle('hidden')">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
            </button>
        </div>
        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="md:hidden hidden bg-gray-700 border-t border-gray-600">
            <a href="#toolkit" class="block py-3 px-4 text-gray-200 hover:bg-gray-600">SIU Toolkit</a>
            <a href="#advocacy" class="block py-3 px-4 text-gray-200 hover:bg-gray-600">Advocacy</a>
            <a href="#contact" class="block py-3 px-4 bg-accent text-white font-semibold hover:bg-emerald-600">Get Help Now</a>
        </div>
    </header>

    <!-- Hero Section: Problem/Solution Focused -->
    <section class="bg-white py-20 sm:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h2 class="text-4xl sm:text-6xl font-extrabold text-gray-900 mb-4 tracking-tight">
                Claim Flagged by SIU? <span class="accent-color block sm:inline">Get Fair Treatment.</span>
            </h2>
            <p class="text-xl max-w-4xl mx-auto mb-10 text-gray-600">
                When your insurer's Special Investigation Unit (SIU) flags your claim, the rules change. We provide the essential legal knowledge and resources to protect your rights, finances, and integrity.
            </p>
            <a href="#contact" class="inline-flex items-center justify-center px-10 py-4 border-2 border-accent text-lg font-bold rounded-full text-white bg-accent hover:bg-emerald-600 transition duration-300 shadow-trust transform hover:scale-105">
                Start Your Defense Plan &rarr;
            </a>
            <p class="mt-4 text-sm text-gray-500">Free, confidential, and essential resources provided by PPN.</p>
        </div>
    </section>

    <!-- PPN Core Programs & Resources -->
    <section id="resources" class="py-16 sm:py-20 bg-gray-50 border-t border-gray-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h3 class="text-3xl font-bold text-gray-900 mb-10 text-center border-b-2 border-accent pb-2 mx-auto w-fit">
                Immediate Consumer Empowerment Tools
            </h3>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Tool 1: Clear the Confusion -->
                <div class="bg-white p-6 rounded-xl shadow-lg border border-gray-200">
                    <div class="flex items-center justify-center h-12 w-12 rounded-full bg-blue-100 text-blue-600 mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 8h10M7 12h10m-9 4h4m-3 2h2m-1-4V4m0 0l-3 3m3-3l3 3"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-900 mb-3">Decode the Jargon</h4>
                    <p class="text-gray-600">Instantly translate confusing SIU terms like "EUO," "Reservation of Rights," and "Request for Production" into plain language and actionable steps.</p>
                </div>

                <!-- Tool 2: Protect Your Timeline -->
                <div class="bg-white p-6 rounded-xl shadow-lg border border-gray-200">
                    <div class="flex items-center justify-center h-12 w-12 rounded-full bg-yellow-100 text-yellow-600 mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-900 mb-3">Know Your State Deadlines</h4>
                    <p class="text-gray-600">Access state-specific claim handling regulations to track when your insurer must send you notices, request information, or make a decision.</p>
                </div>

                <!-- Tool 3: Access Vetted Support -->
                <div class="bg-white p-6 rounded-xl shadow-lg border border-gray-200">
                    <div class="flex items-center justify-center h-12 w-12 rounded-full bg-red-100 text-red-600 mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold text-gray-900 mb-3">Connect to Legal Aid</h4>
                    <p class="text-gray-600">Quickly find non-profit legal aid partners and consumer attorneys specializing in fighting insurance claim denials and bad faith practices.</p>
                </div>

            </div>
        </div>
    </section>

    <!-- Comprehensive SIU Rights Toolkit Section (Tabs) -->
    <section id="toolkit" class="py-16 sm:py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h3 class="text-3xl font-bold text-gray-900 mb-10 text-center border-b-2 border-gray-300 pb-2 mx-auto w-fit">
                The Policyholder's SIU Defense Toolkit
            </h3>

            <!-- Tab Buttons -->
            <div class="flex flex-wrap justify-center border-b border-gray-200 mb-8">
                <button class="tab-button active py-3 px-6 text-lg font-medium text-gray-600 focus:outline-none" data-tab="tab1">
                    Your Rights During an EUO
                </button>
                <button class="tab-button py-3 px-6 text-lg font-medium text-gray-600 hover:text-gray-800 focus:outline-none" data-tab="tab2">
                    Required Documentation Checklists
                </button>
                <button class="tab-button py-3 px-6 text-lg font-medium text-gray-600 hover:text-gray-800 focus:outline-none" data-tab="tab3">
                    Fighting a Claim Denial
                </button>
            </div>

            <!-- Tab Content (Initial Content is for EUO) -->
            <div id="tab-content" class="bg-gray-50 p-6 sm:p-10 rounded-xl shadow-inner border border-gray-100">
                <!-- Tab 1 Content: EUO Rights -->
                <div id="tab1-content" class="tab-content">
                    <h4 class="text-2xl font-semibold accent-color mb-4">Examination Under Oath (EUO): What to Know</h4>
                    <p class="text-gray-700 mb-6">An EUO is a formal, sworn interview conducted by the insurer's attorney. **You have the right to legal representation.** Never attend an EUO without consulting an attorney first.</p>
                    <ul class="list-none space-y-3 text-gray-700">
                        <li class="flex items-start">
                            <span class="text-xl mr-2 accent-color">&check;</span>
                            <div>**The Right to Counsel:** You are entitled to have an attorney present to object to improper questions and advise you.</div>
                        </li>
                        <li class="flex items-start">
                            <span class="text-xl mr-2 accent-color">&check;</span>
                            <div>**The Right to Review:** You may request and review the transcript before signing it to ensure accuracy.</div>
                        </li>
                        <li class="flex items-start">
                            <span class="text-xl mr-2 accent-color">&check;</span>
                            <div>**The Right to Clarity:** If a question is unclear, you have the right to ask for clarification before answering.</div>
                        </li>
                    </ul>
                </div>
                <!-- Tab 2 Content (Hidden by default) -->
                <div id="tab2-content" class="tab-content hidden">
                    <h4 class="text-2xl font-semibold accent-color mb-4">Essential Documentation Checklists</h4>
                    <p class="text-gray-700">Organized documents are your best defense. We provide checklists for different claim types to ensure you have everything SIU may request.</p>
                    <a href="#" class="text-blue-600 hover:underline mt-4 inline-block">Download the Full Documentation Checklist (PDF)</a>
                </div>
                <!-- Tab 3 Content (Hidden by default) -->
                <div id="tab3-content" class="tab-content hidden">
                    <h4 class="text-2xl font-semibold accent-color mb-4">Next Steps After a Denial</h4>
                    <p class="text-gray-700">An SIU-related denial is not the end. Learn the steps for filing a formal complaint with your State Department of Insurance (DOI) and finding legal representation for a bad faith lawsuit.</p>
                    <a href="#" class="text-blue-600 hover:underline mt-4 inline-block">View DOI Complaint Guide</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Policy Advocacy & Partnership Section -->
    <section id="advocacy" class="py-16 sm:py-20 bg-gray-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h3 class="text-3xl font-bold accent-color mb-6 text-center">
                Driving Systemic Change
            </h3>
            <p class="text-lg text-gray-300 text-center mb-12 max-w-3xl mx-auto">
                Our mission goes beyond educating individuals. We use aggregated data to advocate for laws that hold large insurers accountable for fair claims practices.
            </p>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
                <div>
                    <h4 class="text-xl font-semibold mb-3">Our Advocacy Focus: The PPN Scorecard</h4>
                    <p class="text-gray-400 mb-4">We are developing the **PPN Accountability Scorecard**—a public resource that tracks state-level progress on mandated SIU transparency, timely claim processing, and consumer protection laws. This scorecard will be shared with regulators and legislative bodies.</p>
                    <a href="#" class="text-accent hover:text-emerald-400 font-semibold transition duration-150">Learn About Our 2026 Policy Goals &rarr;</a>
                </div>
                <div>
                    <h4 class="text-xl font-semibold mb-3">Partner with Us</h4>
                    <p class="text-gray-400 mb-4">If you are a legal aid organization, consumer law firm, or community support group, let's collaborate to maximize consumer protection and share resources. Partnership inquiries are welcome.</p>
                    <a href="#contact" class="text-accent hover:text-emerald-400 font-semibold transition duration-150">Contact Our Partnership Team &rarr;</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact & Get Help Form -->
    <section id="contact" class="py-16 sm:py-20 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
            <h3 class="text-3xl font-bold text-gray-900 mb-10 text-center border-b-2 border-accent pb-2 mx-auto w-fit">
                Request Your Free Personalized Resources
            </h3>

            <div class="bg-gray-50 p-8 rounded-xl shadow-2xl border-2 border-accent">
                <form id="contactForm">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 mb-6">
                        <div>
                            <label for="name" class="block text-sm font-medium text-gray-700 mb-2">Full Name</label>
                            <input type="text" id="name" name="name" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent">
                        </div>
                        <div>
                            <label for="email" class="block text-sm font-medium text-gray-700 mb-2">Email Address</label>
                            <input type="email" id="email" name="email" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent">
                        </div>
                    </div>

                    <div class="mb-6">
                        <label for="claim_type" class="block text-sm font-medium text-gray-700 mb-2">Type of Claim Under SIU Review</label>
                        <select id="claim_type" name="claim_type" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent">
                            <option value="">Select one...</option>
                            <option value="Property">Property (Home, Fire, Storm)</option>
                            <option value="Auto">Auto (Accident, Theft, Injury)</option>
                            <option value="Health">Health / Disability</option>
                            <option value="Other">Other</option>
                        </select>
                    </div>

                    <div class="mb-6">
                        <label for="state" class="block text-sm font-medium text-gray-700 mb-2">Your State (For accurate legal guidance)</label>
                        <input type="text" id="state" name="state" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent">
                    </div>

                    <button type="submit" class="w-full py-4 bg-accent text-white font-bold rounded-full hover:bg-emerald-600 transition duration-200 shadow-lg transform hover:scale-[1.01]">
                        Send My Resources Now
                    </button>
                </form>

                <div id="success-message" class="hidden mt-6 p-4 bg-green-100 text-green-700 rounded-lg text-center font-medium border border-green-300">
                    Thank you, [Name]! We have sent your personalized SIU Resources to your email. Please check your spam folder.
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <div class="mb-4 text-xl font-bold accent-color">Policyholder Protection Network (PPN)</div>
            <p class="text-sm text-gray-400 mb-6 max-w-md mx-auto">
                PPN is a pending 501(c)(3) educational non-profit. We do not provide legal advice or attorney services. We provide education, advocacy, and trusted referrals.
            </p>
            <div class="flex justify-center space-x-6 text-gray-400">
                <a href="#" class="hover:text-white transition duration-150">Privacy Policy</a>
                <a href="#" class="hover:text-white transition duration-150">Board & Staff</a>
                <a href="#" class="hover:text-white transition duration-150">Contact Us</a>
            </div>
            <p class="mt-6 text-xs text-gray-500">&copy; 2026 Policyholder Protection Network. All rights reserved.</p>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const tabs = document.querySelectorAll('.tab-button');
            const contentDivs = document.querySelectorAll('.tab-content');
            
            // Function to handle tab switching
            function switchTab(tabId) {
                // Remove active class from all buttons and hide all content
                tabs.forEach(tab => tab.classList.remove('active'));
                contentDivs.forEach(content => content.classList.add('hidden'));

                // Add active class to the clicked button
                document.querySelector(`.tab-button[data-tab="${tabId}"]`).classList.add('active');
                
                // Show the corresponding content
                document.getElementById(`${tabId}-content`).classList.remove('hidden');
            }

            // Add click listeners to all tab buttons
            tabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    const tabId = tab.getAttribute('data-tab');
                    switchTab(tabId);
                });
            });

            // Form Submission Handler
            const contactForm = document.getElementById('contactForm');
            contactForm.addEventListener('submit', function(event) {
                event.preventDefault(); 
                
                const name = document.getElementById('name').value;
                
                // Simulate form submission and server processing
                console.log("PPN Resource Request Submitted by:", name);

                // Show success message and personalize it
                const successMessage = document.getElementById('success-message');
                successMessage.innerHTML = `Thank you, ${name}! We have sent your personalized SIU Resources to your email. Please check your spam folder.`;
                successMessage.classList.remove('hidden');
                
                // Clear the form and hide the message after a few seconds
                contactForm.reset();
                setTimeout(() => {
                    successMessage.classList.add('hidden');
                }, 8000); 
            });

            // Initialize the first tab as active on load
            switchTab('tab1');
        });
    </script>
</body>
</html>

