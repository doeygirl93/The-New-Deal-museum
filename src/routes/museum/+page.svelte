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
                The Great Depression began after the stock market crash of 1929, triggering massive unemployment,
                bank failures, and economic collapse across the United States. By 1933, nearly one in four Americans
                was out of work, and confidence in the government had collapsed. Franklin D. Roosevelt was elected
                on a promise to deliver a “New Deal” — a series of programs aimed at Relief, Recovery, and Reform.
            </p>

            <!-- IMAGE SLOT -->
            <div class="mt-6">
                <!-- ADD IMAGE HERE -->
                <!-- Ideal image: A dramatic Great Depression breadline photo -->
                <!-- Example: <img src="/images/breadline.jpg" class="rounded-lg shadow-lg w-full max-w-xl" /> -->
            </div>
        </section>

        <!-- WHO WAS INVOLVED -->
        <section id="who-involved" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-8">Who Was Involved?</h2>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl">

                <!-- CARD 1 -->
                <div class="bg-[#1a1a1d] p-6 rounded-xl border border-gray-700">
                    <h3 class="text-2xl font-semibold mb-2">Franklin D. Roosevelt</h3>
                    <p>President who created and led the New Deal, reshaping the federal government’s role.</p>

                    <!-- IMAGE SLOT -->
                    <!-- Ideal: FDR giving a Fireside Chat -->
                </div>

                <!-- CARD 2 -->
                <div class="bg-[#1a1a1d] p-6 rounded-xl border border-gray-700">
                    <h3 class="text-2xl font-semibold mb-2">Eleanor Roosevelt</h3>
                    <p>Advocated for civil rights, women, and the poor; influenced social welfare programs.</p>

                    <!-- IMAGE SLOT -->
                    <!-- Ideal: Eleanor Roosevelt speaking or visiting workers -->
                </div>

                <!-- CARD 3 -->
                <div class="bg-[#1a1a1d] p-6 rounded-xl border border-gray-700">
                    <h3 class="text-2xl font-semibold mb-2">Harry Hopkins</h3>
                    <p>Directed major relief programs like the WPA and FERA, putting millions back to work.</p>

                    <!-- IMAGE SLOT -->
                    <!-- Ideal: Hopkins with WPA workers -->
                </div>

                <!-- CARD 4 -->
                <div class="bg-[#1a1a1d] p-6 rounded-xl border border-gray-700">
                    <h3 class="text-2xl font-semibold mb-2">Huey Long</h3>
                    <p>Critic of the New Deal who pushed for more radical wealth redistribution.</p>

                    <!-- IMAGE SLOT -->
                    <!-- Ideal: Huey Long giving a speech -->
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
                The New Deal’s legacy is visible in modern debates about government spending, stimulus checks,
                infrastructure bills, and social safety nets. Programs like Social Security, unemployment insurance,
                and federal job programs all trace their origins to the New Deal. During the COVID-19 pandemic,
                government relief efforts echoed New Deal strategies to stabilize the economy.
            </p>
        </section>

        <!-- WHY THIS MATTERS -->
        <section id="importance" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-4">Why This Matters</h2>
            <p class="text-lg leading-relaxed max-w-3xl">
                The New Deal reshaped American expectations of government, establishing the idea that the federal
                government has a responsibility to protect citizens during economic crises. Understanding the New Deal
                helps us understand modern political debates, economic policies, and the foundations of the American
                welfare state.
            </p>
        </section>

        <!-- IMAGE GALLERY -->
        <section id="gallery" class="scroll-mt-20">
            <h2 class="text-4xl font-bold mb-6">Image Gallery</h2>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

                <!-- GALLERY IMAGE SLOT 1 -->
                <!-- Ideal: CCC workers planting trees -->

                <!-- GALLERY IMAGE SLOT 2 -->
                <!-- Ideal: WPA workers building roads -->

                <!-- GALLERY IMAGE SLOT 3 -->
                <!-- Ideal: Social Security card from the 1930s -->

            </div>
        </section>

        <!-- SOURCES -->
        <section id="sources" class="scroll-mt-20 pb-20">
            <h2 class="text-4xl font-bold mb-4">Sources (MLA)</h2>
            <ul class="list-disc ml-6 space-y-2 text-gray-300">
                <li>Source list goes here…</li>
            </ul>
        </section>

    </main>
</div>
