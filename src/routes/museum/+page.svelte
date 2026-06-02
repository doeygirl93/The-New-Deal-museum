<script lang="ts">
    // Optional: smooth scrolling behavior
</script>

<div class="flex min-h-screen bg-[#0d0d0f] text-gray-200">

    <!-- SIDEBAR -->
    <nav class="w-64 fixed left-0 top-0 h-full bg-[#111113] border-r border-gray-700 p-6 space-y-6">
        <h1 class="text-2xl font-bold tracking-wide mb-8">The New Deal</h1>

        <a href="#what-happened" class="block hover:text-blue-400 transition">What Happened</a>
        <a href="#who-involved" class="block hover:text-blue-400 transition">Who Was Involved</a>
        <a href="#effects" class="block hover:text-blue-400 transition">Short & Long-Term Effects</a>
        <a href="#today" class="block hover:text-blue-400 transition">Connection to Today</a>
        <a href="#importance" class="block hover:text-blue-400 transition">Why This Matters</a>
        <a href="#gallery" class="block hover:text-blue-400 transition">Image Gallery</a>
        <a href="#sources" class="block hover:text-blue-400 transition">Sources</a>
    </nav>

    <!-- MAIN CONTENT -->
    <main class="ml-64 w-full p-12 space-y-32">

        <!-- WHAT HAPPENED -->
        <section id="what-happened" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-4">What Happened?</h2>
            <p class="text-lg leading-relaxed max-w-3xl">
                To understand the New Deal, you must first understand why it even happened in the first place. 
                The Great Depression began after the stock market crash of 1929, causing  massive unemployment,
                bank failures, and economic collapse across the United States. 
                Prior to the New Deal, American engaged with laissez-faire capitalism. That is defined as the idea that 
                the government should stay out of interfering with the market and let free markets correct themselves.
                Soon Franklin D. Roosevelt was elected on a promise that he would start the "New Deal". 
                Which is a series of economic, social and politcal reforms, during 1933 to 1938, aimed at delivering the three Rs. 
                First R is Relief which aimed to provide immediate help for the unemployed and poor including Job programs and stabilizing crop prices for Farmers.
                Second is Recovery which aimed to restart the economy which including stablizing and inpecting banks.
                It also included starting agencies like the NRA to help workers get fair wages, get rid of child labor and set working hours.
                Finally, Reform which aimed to prevent future depressions which include many agencies, programs that
                 guarantee back deposits, regulate wall street, establishing social security which is a saftey net for elderly, disabled people and unemployed. 
                Further it estblished labor rights which protected workers rights to unionize and collectively bargin with employers.
                The new deal sucessfully expanded the federal goverment's authority and boosted goverment trust. And it created new public expectations of the goverment's responsiblity towards its citizens.

            </p>

            <div class="mt-6">
                <img src="/breadline.jpg" class="rounded-lg shadow-lg w-full max-w-xl" alt="food line" />
            </div>
        </section>

        <!-- WHO WAS INVOLVED -->
        <section id="who-involved" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-8">Who Was Involved?</h2>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl">

                <!-- CARD 1 -->
                <div class="bg-[#1a1a1d] p-6 rounded-xl border border-gray-700">
                    <h3 class="text-2xl font-semibold mb-2">Franklin D. Roosevelt</h3>
                    <p class="font-bold font-mono">President who created and led the New Deal, reshaping the federal government’s role.</p>
                    <br>
                    <p> He impacted the new deal as he was litteraly the one who created and started it.
                        He fundamentally expanded the power of the federal government, establishing the expectation 
                        that the state must intervene the market during economic crises</p>
                     <img src="FDR.webp" class="m-3 rounded-lg shadow-lg w-full max-w-xl" alt="prezz" />
                </div>

                <div class="bg-[#1a1a1d] p-6 rounded-xl border border-gray-700">
                    <h3 class="text-2xl font-semibold mb-2">Eleanor Roosevelt</h3>
                    <p class="font-bold font-mono">Advocated for civil rights, women, and the poor ultimately influenced social welfare programs.</p>
                    <br>
                    <p> 
                        She seved as the eyes and ears of the admintration and traveled and reported directly to FDR of the struggles of the citizens.
                        She adocated for the civil rights and youth progras and the inclusion of women and marginalized minorities in New Deal initiatives.
                        She also happens to be the first lady.
                    </p>
                    <img src="ER.jpg" class="m-3 rounded-lg shadow-lg w-full max-w-xl" alt="food line" />
                    
                </div>

                <!-- CARD 3 -->
                <div class="bg-[#1a1a1d] p-6 rounded-xl border border-gray-700">
                    <h3 class="text-2xl font-semibold mb-2">Harry Hopkins</h3>
                    <p class="font-bold font-mono">Directed major relief programs like the WPA and FERA, putting millions back to work.</p>
                    <br>
                    <p> 
                        He made heavy push to get rid of unemployment. he directed billions of dollars in federal aid through the Federal Emergency Relief Administration 
                        and later led WPA, this put  to work building vital infrastructure and public facilities.
                    </p>
                    <img src="HR.jpg" class="m-3 rounded-lg shadow-lg w-full max-w-xl" alt="Harry dud" />
                
                </div>

                <!-- CARD 4 -->
                <div class="bg-[#1a1a1d] p-6 rounded-xl border border-gray-700">
                    <h3 class="text-2xl font-semibold mb-2">Frances Perkins </h3>
                    <p class=" font-bold font-mono">The first woman appointed to the US Cabinet.</p>
                    <br>
                    <p> 
                         As the secratary of labor, She was heavy help the development of the Social Security Act
                          and the Fair Labor Standards Act. Her work established historic labor rights,
                           including the first federal minimum wage, maximum hour limits on work weeks, 
                           and limiting child labor
                    </p>
                    <img src="FP.jpg" class="m-3 rounded-lg shadow-lg w-full max-w-xl" alt="Harry dud" />
                
                </div>

            </div>
        </section>

        <!-- EFFECTS -->
        <section id="effects" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-6">Short & Long-Term Effects</h2>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-12 max-w-4xl">

                <div>
                    <h3 class="text-2xl font-semibold mb-2">Short-Term</h3>
                    <ul class="list-disc ml-6 space-y-2">
                        <li>Millions gained jobs through WPA, CCC, and PWA.</li>
                        <li>Banks stabilized through FDIC insurance.</li>
                        <li>Farmers received aid through the AAA.</li>
                        <li>Public confidence in government began to return.</li>
                    </ul>
                </div>

                <div>
                    <h3 class="text-2xl font-semibold mb-2">Long-Term</h3>
                    <ul class="list-disc ml-6 space-y-2">
                        <li>Social Security became a permanent safety net.</li>
                        <li>FDIC still protects bank deposits today.</li>
                        <li>Labor protections like minimum wage and unions strengthened.</li>
                        <li>The federal government took a lasting role in economic regulation.</li>
                    </ul>
                </div>

            </div>
        </section>

        <!-- CONNECTION TO TODAY -->
        <section id="today" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-4">Connection to Today</h2>
            <p class="text-lg leading-relaxed max-w-3xl">
                The New Deal’s legacy is visible in more modern debates about foverment spending, stimulus checks and social programs. 
                For example during the COVID 19 pandemic the people expected major goverment relief efforts with strategies that often echoed
                the New Deal to stablize the economy, 
                provide employment and help support citzens.
            </p>
        </section>

        <!-- WHY THIS MATTERS -->
        <section id="importance" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-4">Why This Matters</h2>
            <p class="text-lg leading-relaxed max-w-3xl">
                The New Deal reshaped American expectations of government, establishing the idea that the federal
                government has a responsibility to protect citizens during economic crises. Understanding the New Deal
                helps us understand the base of modern political debates, economic policies, and the foundations of the American
                econmic state.
            </p>
        </section>

        <!-- IMAGE GALLERY -->
        <section id="gallery" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-6">Image Gallery</h2>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

                <!-- GALLERY IMAGE SLOT 1 -->
                 <img src="GD1.jpg" class="m-3 rounded-lg shadow-lg w-full max-w-xl" alt="Harry dud" />
                <!-- Ideal: CCC workers planting trees -->

                <!-- GALLERY IMAGE SLOT 2 -->
                 <img src="GD2.jpg" class="m-3 rounded-lg shadow-lg w-full max-w-xl" alt="Harry dud" />
                <!-- Ideal: WPA workers building roads -->

                <!-- GALLERY IMAGE SLOT 3 -->
                 <img src="GD3.jpg" class="m-3 rounded-lg shadow-lg w-full max-w-xl" alt="Harry dud" />
                <!-- Ideal: Social Security card from the 1930s -->

            </div>
        </section>

        <!-- SOURCES -->
        <section id="sources" class="scroll-mt-20 pb-20">
            <h2 class="text-4xl font-bold mb-4">Sources (MLA)</h2>
            <ul class="list-disc ml-6 space-y-2 text-gray-300">
                <li>
                    Library of Congress. “President Franklin Delano Roosevelt and the New Deal.” Library of Congress, Washington, D.C. 20540 USA, Library of Congress, 2022, www.loc.gov/classroom-materials/united-states-history-primary-source-timeline/great-depression-and-world-war-ii-1929-1945/franklin-delano-roosevelt-and-the-new-deal/.
                </li>
                <li>
                    “The New Deal | Gilder Lehrman Institute of American History.” Gilderlehrman.org, 2025, www.gilderlehrman.org/history-resources/essays/new-deal.
                </li>
                <li>
                    “Khan Academy.” Khanacademy.org, 2023, www.khanacademy.org/humanities/ap-us-history/period-7/apush-the-new-deal-lesson/a/the-new-deal.
                </li>
                <li>
                    “New Deal.” National Archives, 15 Aug. 2016, www.archives.gov/research/alic/reference/new-deal.html.
                </li>
                <li>
                    Roosevelt House. “The New Deal in New York City, 1933—1943.” Roosevelt House Public Policy Institute at Hunter College, 2025, www.roosevelthouse.hunter.cuny.edu/exhibits/new-deal-new-york-city/.
                </li>

            </ul>
        </section>

    </main>
</div>
