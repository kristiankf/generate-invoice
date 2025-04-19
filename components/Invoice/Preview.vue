<template>
    <div class="mx-auto">
        <div class="mx-auto max-w-[500px] mb-4 text-center">
            Here is a preview of how your invoice will look like
        </div>

        <div class="invoice">

            <!-- top -->
            <div class="">
                <!-- company info and logo -->
                <div class=" company-info">
                    <!-- company info -->
                    <div class="">
                        <p class="">
                            {{ formStore.form.sellerDetails.businessName }}
                        </p>
                        <p class="">
                            {{ formStore.form.sellerDetails.businessAddress.street }}
                        </p>
                        <p class="">
                            {{ formStore.form.sellerDetails.businessAddress.city }}, {{
                                formStore.form.sellerDetails.businessAddress.country }}.
                        </p>
                    </div>

                    <!-- logo -->
                    <div class="company-logo">

                        <img v-if="formStore.form.sellerDetails.logo" class="" :src="formStore.form.sellerDetails.logo"
                            alt="logo">

                    </div>
                </div>

                <!-- Invoice title -->
                <div class="invoice-title">
                    <p class="">
                        Invoice
                    </p>
                </div>

                <!-- customer info and invoice details -->
                <div class="details-container">
                    <!-- customer info -->
                    <div class="">
                        <p class=" ">
                            Bill To
                        </p>
                        <!-- client name -->
                        <p class="">
                            {{ formStore.form.clientDetails.clientName }}
                        </p>
                        <!-- business name -->
                        <p v-if="formStore.form.clientDetails.businessName" class="">
                            {{ formStore.form.clientDetails.businessName }}
                        </p>
                        <!-- email -->
                        <p v-if="formStore.form.clientDetails.email" class="">
                            {{ formStore.form.clientDetails.email }}
                        </p>
                        <!-- address street -->
                        <p class="">
                            {{ formStore.form.clientDetails.businessAddress.street }}
                        </p>
                        <!-- address country and city -->
                        <p class="">
                            {{ formStore.form.clientDetails.businessAddress.street }}, {{
                                formStore.form.clientDetails.businessAddress.street }}.
                        </p>
                    </div>

                    <!-- customer info -->
                    <div class="">
                        <table class="">
                            <tbody>
                                <!-- invoice number -->
                                <tr class="">
                                    <td class=""><span class="">Invoice
                                            #</span>
                                    </td>
                                    <td class=""><span class="">{{
                                        formStore.form.invoiceDetails.invoiceNo }}</span></td>
                                </tr>
                                <!-- invoice date -->
                                <tr>
                                    <td class=""><span class="">Invoice
                                            Date</span></td>
                                    <td class=""><span class="">{{
                                        dayjs(formStore.form.invoiceDetails.invoiceDate).format("DD MMM, YY")
                                            }}</span>
                                    </td>
                                </tr>
                                <!-- Due date -->
                                <tr>
                                    <td class=""><span class="">Due
                                            Date</span></td>
                                    <td class=" "><span class="">{{
                                        dayjs(formStore.form.invoiceDetails.dueDate).format("DD MMM, YY") }}</span>
                                    </td>
                                </tr>
                                <!-- tax number -->
                                <tr v-if="formStore.form.sellerDetails.taxId">
                                    <td class=""><span class="">Tax
                                            Number</span></td>
                                    <td class=""><span class="">{{
                                        formStore.form.sellerDetails.taxId }}</span>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>

                </div>
                <!-- Table Data -->
                <table class="">
                    <thead>
                        <tr class="">
                            <th class="">QTY</th>
                            <th class="">Description</th>
                            <th class=" ">Unit Price</th>
                            <th class="">Amount</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="item in formStore.form.itemDetails.items" :key="item.id" class="">
                            <td class="">{{ item.quantity }}</td>
                            <td class=" ">{{ item.description }}</td>
                            <td class="">{{ item.unitPrice }}</td>
                            <td class="">
                                <span>{{ currency }}</span>{{ item.unitPrice! *
                                    item.quantity! }}
                            </td>
                        </tr>
                    </tbody>
                </table>

                <!-- totals -->
                <div class=" totals-container">
                    <div class="">
                        <p class="">
                            <span class="">Subtotal</span>
                            <span>{{ currency }}{{ formStore.form.itemDetails.totals.subTotal }}</span>
                        </p>
                        <p v-if="formStore.form.itemDetails.totals.discount" class="">
                            <span class="">Discount</span>
                            <span>{{ currency }}{{ formStore.form.itemDetails.totals.discount }}</span>
                        </p>
                        <template v-if="formStore.form.itemDetails.totals.charges">
                            <p v-for="charge in formStore.form.itemDetails.charges" :key="charge.id" class="">
                                <template v-if="charge.chargeValue">
                                    <span class="">{{ charge.name }}</span>
                                    <span>{{ currency }}
                                        <span v-if="charge.type === 'rate'">{{ charge.chargeValue! *
                                            formStore.form.itemDetails.totals.subTotal! }}({{ charge.chargeValue
                                            }}%)</span>
                                        <span v-if="charge.type === 'value'" class="">{{ charge.chargeValue }}</span>
                                    </span>
                                </template>
                            </p>
                        </template>
                        <p class="total">
                            <span class="">Total</span>
                            <span>{{ currency }}{{ formStore.form.itemDetails.totals.grandTotal }}</span>
                        </p>
                    </div>
                </div>
            </div>

            <!-- buttom information -->
            <div v-if="formStore.form.invoiceDetails.paymentTerms || formStore.form.invoiceDetails.notes"
                class="terms-notes">
                <div class="">
                    <p class="">Terms and Notes</p>
                    <div class="">
                        <p v-if="formStore.form.invoiceDetails.paymentTerms" class="">
                            {{ formStore.form.invoiceDetails.paymentTerms }}</p>
                        <p v-if="formStore.form.invoiceDetails.notes" class="">{{ formStore.form.invoiceDetails.notes }}
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <div ref="invoiceRef" id="invoice" class="invoice-alt">
            <div class="">
                <h1>This is the heading</h1>
            </div>
            <div class="">
                <ul>
                    <li>hi</li>
                    <li>hello</li>
                    <li>shit</li>
                </ul>
            </div>
        </div>

        <div class="flex justify-center items-center my-5">
            <UButton size="xl" leading-icon="material-symbols:download-rounded" @click="printInvoice" color="neutral">
                Download
                Your
                Invoice
            </UButton>
        </div>
    </div>
</template>

<script setup lang="ts">
import dayjs from 'dayjs';

// import html2pdf from "html2pdf"

const formStore = useFormStore()
const currency = formStore.form.invoiceDetails.currency

// Reference to the invoice section
const invoiceRef = ref<HTMLElement | null>(null);

const printInvoice = async () => {
    if (import.meta.server) return; // Prevents execution on the server

    console.log('shiiiiiiittttt')

    await nextTick(); // Ensures DOM updates are done before PDF generation

    // @ts-expect-error bypasstypescript
    const html2pdf = (await import("html2pdf.js")).default;

    const element = document.getElementById("invoice");

    const worker = html2pdf().from(element).save();
    console.log(worker)
};


</script>

<style scoped>
.invoice-alt {
    background: red;
}

.invoice {
    width: 100%;
    max-width: 793.7px;
    /* 210mm in pixels */
    aspect-ratio: 1 / 1.414;
    background-color: white;
    box-shadow: 0px 4px 6px rgba(0, 0, 0, 0.1);
    border: 1px solid #e5e7eb;
    padding: 5%;
    margin: 0 auto;
    color: black;
    display: flex;
    flex-direction: column;
    gap: 20px;
    justify-content: space-between;
    font-family: 'Arial', sans-serif;
}

@media (min-width: 793.7px) {
    .invoice {
        padding: 50px;
    }
}

/* Company Info and Logo */
.company-info {
    display: flex;
    justify-content: space-between;
}

.company-info div {
    width: 45%;
}

.company-logo {
    width: 30%;
}

.company-logo img {
    width: 100%;
    height: auto;
}

/* Invoice Title */
.invoice-title {
    display: flex;
    justify-content: flex-end;
    margin: 20px 0;
    font-weight: bold;
    font-size: clamp(16px, 4vw, 80px);
    color: #1e40af;
    /* Adjust color as needed */
    text-transform: uppercase;
    letter-spacing: 3px;
}

@media (min-width: 793.7px) {
    .invoice-title {
        font-size: 35px;
        margin: 40px 0;
    }
}

/* Customer and Invoice Details */
.details-container {
    display: flex;
    justify-content: space-between;
    gap: 16px;
    margin: 20px 0;
}

.details-container div {
    width: 45%;
}

/* Table Styling */
table {
    width: 100%;
    border-collapse: collapse;
    font-size: 14px;
}

th,
td {
    padding: 8px;
    text-align: left;
    border-bottom: 1px solid #e5e7eb;
}

th {
    background-color: #1e40af;
    color: white;
    text-align: center;
}

tr:nth-child(odd) {
    background-color: #f3f4f6;
}

/* Totals */
.totals-container {
    display: flex;
    justify-content: flex-end;
    border-top: 2px solid #1e40af;
    padding-top: 10px;
}

.totals-container div {
    width: 40%;
}

.totals-container p {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid #1e40af;
}

.totals-container .total {
    background-color: #eef2ff;
    color: #1e40af;
    font-weight: bold;
}

/* Terms and Notes */
.terms-notes {
    display: flex;
    justify-content: flex-start;
}

.terms-notes div {
    width: 40%;
}

.terms-notes p {
    margin-bottom: 8px;
    font-weight: bold;
    color: #1e40af;
}
</style>