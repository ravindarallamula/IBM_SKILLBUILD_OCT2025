AI TRAVEL PLANNER FOR STUDENTS
https://student-voyager-24aae.buildaispace.app

CODE:

Layout
"use client";

import React from "react";
import Link from "next/link";
import { createPageUrl } from "@/utils";
import { Plane, Menu, User, LogOut } from "lucide-react";
import useAppLevelAuth from "@/hooks/useAppLevelAuth";
import { useRouter } from "next/navigation";
import {
  Sheet,
  SheetContent,
  SheetTrigger,
} from "@/components/ui/sheet";
import { Button } from "@/components/ui/button";
import { CopilotKit } from "@copilotkit/react-core";

const navLinks = [
  { name: "My Trips", path: "Home" },
];

interface LayoutProps {
  children: React.ReactNode;
  currentPageName?: string;
}

export default function Layout({ children, currentPageName }: LayoutProps) {
  const { isLoggedIn, logout } = useAppLevelAuth();
  const router = useRouter();

  if (currentPageName === "Landing") {
    return <>{children}</>;
  }

  const handleLogout = async () => {
    await logout();
    router.push(createPageUrl("login"));
  };

  return (
    <CopilotKit>
      <div className="flex flex-col min-h-screen bg-slate-50">
        <header className="sticky top-0 z-50 w-full border-b bg-white/80 backdrop-blur-lg">
          <div className="container mx-auto flex h-16 items-center justify-between px-4">
            <Link href={createPageUrl("Home")} className="flex items-center gap-2 font-bold text-lg text-slate-800">
              <Plane className="h-6 w-6 text-blue-600" />
              <span>Student Voyager</span>
            </Link>
            <nav className="hidden md:flex items-center gap-6">
              {isLoggedIn && (navLinks || []).map((link) => (
                <Link
                  key={link.name}
                  href={createPageUrl(link.path)}
                  className="text-sm font-medium text-slate-600 transition-colors hover:text-blue-600"
                >
                  {link.name}
                </Link>
              ))}
            </nav>
            <div className="flex items-center gap-4">
              {isLoggedIn ? (
                <Button onClick={handleLogout} variant="ghost" size="sm">
                  <LogOut className="h-4 w-4 mr-2" />
                  Logout
                </Button>
              ) : (
                <Link href={createPageUrl("login")}>
                  <Button size="sm">
                    <User className="h-4 w-4 mr-2" />
                    Login
                  </Button>
                </Link>
              )}
              <div className="md:hidden">
                <Sheet>
                  <SheetTrigger asChild>
                    <Button variant="outline" size="icon">
                      <Menu className="h-5 w-5" />
                    </Button>
                  </SheetTrigger>
                  <SheetContent side="right">
                    <div className="flex flex-col gap-6 p-6">
                      <Link href={createPageUrl("Home")} className="flex items-center gap-2 font-bold text-lg text-slate-800">
                        <Plane className="h-6 w-6 text-blue-600" />
                        <span>Student Voyager</span>
                      </Link>
                      <nav className="flex flex-col gap-4">
                        {isLoggedIn && (navLinks || []).map((link) => (
                          <Link
                            key={link.name}
                            href={createPageUrl(link.path)}
                            className="text-base font-medium text-slate-700 hover:text-blue-600"
                          >
                            {link.name}
                          </Link>
                        ))}
                      </nav>
                    </div>
                  </SheetContent>
                </Sheet>
              </div>
            </div>
          </div>
        </header>
        <main className="flex-1 container mx-auto p-4 md:p-8">
          {children}
        </main>
      </div>
    </CopilotKit>
  );
}

Home
import React, { useState, useEffect } from "react";
import { Trip } from "@/entities/Trip";
import useAppLevelAuth from "@/hooks/useAppLevelAuth";
import { useToast } from "@/components/ui/use-toast";
import { Button } from "@/components/ui/button";
import { PlusCircle, Compass } from "lucide-react";
import TripForm from "../components/trips/TripForm";
import TripsList from "../components/trips/TripsList";

export default function HomePage() {
  const { isLoggedIn } = useAppLevelAuth();
  const { toast } = useToast();
  const [trips, setTrips] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);
  const [isFormOpen, setIsFormOpen] = useState(false);
  const [editingTrip, setEditingTrip] = useState<any | null>(null);

  useEffect(() => {
    if (isLoggedIn) {
      loadTrips();
    } else {
      setLoading(false);
    }
  }, [isLoggedIn]);

  const loadTrips = async () => {
    setLoading(true);
    try {
      const data = await Trip.list("startDate:asc");
      setTrips(data);
    } catch (error) {
      console.error("Failed to load trips:", error);
      toast({
        title: "Error",
        description: "Could not load your trips.",
        variant: "destructive",
      });
    } finally {
      setLoading(false);
    }
  };

  const handleFormSuccess = (trip: any) => {
    if (editingTrip) {
      setTrips(trips.map((t) => (t.id === trip.id ? trip : t)));
    } else {
      setTrips([trip, ...trips]);
    }
    setIsFormOpen(false);
    setEditingTrip(null);
    loadTrips(); // to re-sort
  };

  const handleEdit = (trip: any) => {
    setEditingTrip(trip);
    setIsFormOpen(true);
  };

  const handleDelete = async (id: string) => {
    try {
      await Trip.delete(id);
      setTrips(trips.filter((t) => t.id !== id));
      toast({ title: "Success", description: "Trip deleted." });
    } catch (error) {
      console.error("Failed to delete trip:", error);
      toast({
        title: "Error",
        description: "Could not delete the trip.",
        variant: "destructive",
      });
    }
  };

  if (!isLoggedIn && !loading) {
    return (
      <div className="text-center py-20">
        <Compass className="mx-auto h-12 w-12 text-slate-400" />
        <h2 className="mt-4 text-2xl font-bold text-slate-800">Welcome to Student Voyager</h2>
        <p className="mt-2 text-slate-600">Log in to start planning your next adventure.</p>
      </div>
    );
  }

  return (
    <div className="space-y-8">
      <div className="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
        <div>
          <h1 className="text-3xl font-bold text-slate-800">My Trips</h1>
          <p className="text-slate-600 mt-1">Your adventures await. Plan and manage your trips here.</p>
        </div>
        <Button onClick={() => { setEditingTrip(null); setIsFormOpen(true); }}>
          <PlusCircle className="h-4 w-4 mr-2" />
          Plan New Trip
        </Button>
      </div>

      <TripsList
        trips={trips}
        loading={loading}
        onEdit={handleEdit}
        onDelete={handleDelete}
      />

      <TripForm
        open={isFormOpen}
        onOpenChange={setIsFormOpen}
        onSuccess={handleFormSuccess}
        editingTrip={editingTrip}
      />
    </div>
  );
  }
Landing
import React from 'react';
import Link from 'next/link';
import { createPageUrl } from '@/utils';
import { Button } from '@/components/ui/button';
import { ArrowRight, Plane, Bot, Backpack, DollarSign, Star } from 'lucide-react';
import useAppLevelAuth from '@/hooks/useAppLevelAuth';

const FeatureCard = ({ icon, title, description }: { icon: React.ElementType, title: string, description: string }) => {
  const Icon = icon;
  return (
    <div className="bg-white p-6 rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300 transform hover:-translate-y-1">
      <div className="flex items-center justify-center h-12 w-12 rounded-full bg-blue-100 text-blue-600 mb-4">
        <Icon className="h-6 w-6" />
      </div>
      <h3 className="text-lg font-bold text-slate-800 mb-2">{title}</h3>
      <p className="text-slate-600 text-sm">{description}</p>
    </div>
  );
};

const TestimonialCard = ({ quote, author, role }: { quote: string, author: string, role: string }) => (
  <div className="bg-white p-6 rounded-xl shadow-lg text-center">
    <div className="flex justify-center mb-3">
      {[...Array(5)].map((_, i) => <Star key={i} className="h-5 w-5 text-yellow-400 fill-current" />)}
    </div>
    <p className="text-slate-600 italic mb-4">"{quote}"</p>
    <p className="font-semibold text-slate-800">{author}</p>
    <p className="text-sm text-slate-500">{role}</p>
  </div>
);

export default function LandingPage() {
  const { isLoggedIn } = useAppLevelAuth();

  return (
    <div className="bg-slate-50 text-slate-800 font-sans">
      {/* Header */}
      <header className="sticky top-0 z-50 w-full bg-white/80 backdrop-blur-lg border-b">
        <div className="container mx-auto flex h-16 items-center justify-between px-4">
          <div className="flex items-center gap-2 font-bold text-lg">
            <Plane className="h-6 w-6 text-blue-600" />
            <span>Student Voyager</span>
          </div>
          <Link href={isLoggedIn ? createPageUrl("Home") : createPageUrl("login")}>
            <Button>
              {isLoggedIn ? 'Go to Dashboard' : 'Get Started'}
              <ArrowRight className="h-4 w-4 ml-2" />
            </Button>
          </Link>
        </div>
      </header>

      {/* Hero Section */}
      <section className="relative py-20 md:py-32 bg-gradient-to-br from-blue-50 to-indigo-100">
        <div className="container mx-auto px-4 text-center">
          <h1 className="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900 mb-6 animate-fade-in-up">
            Travel Smarter, Not Harder
          </h1>
          <p className="max-w-2xl mx-auto text-lg md:text-xl text-slate-600 mb-8 animate-fade-in-up animation-delay-300">
            Student Voyager is your AI-powered travel companion, designed to make your student adventures affordable, organized, and unforgettable.
          </p>
          <Link href={isLoggedIn ? createPageUrl("Home") : createPageUrl("login")}>
            <Button size="lg" className="animate-fade-in-up animation-delay-600">
              Start Planning Your First Trip
              <ArrowRight className="h-5 w-5 ml-2" />
            </Button>
          </Link>
        </div>
      </section>

      {/* Features Section */}
      <section className="py-16 md:py-24 bg-white">
        <div className="container mx-auto px-4">
          <div className="text-center mb-12">
            <h2 className="text-3xl font-bold tracking-tight">All-in-One Trip Management</h2>
            <p className="text-slate-600 mt-2 max-w-xl mx-auto">From AI-powered suggestions to detailed budget tracking, we've got you covered.</p>
          </div>
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <FeatureCard 
              icon={Bot}
              title="AI Itinerary Planner"
              description="Get smart, budget-friendly suggestions for activities, food, and transport based on your interests."
            />
            <FeatureCard 
              icon={Backpack}
              title="Smart Packing Lists"
              description="Never forget an essential again. Generate packing lists tailored to your destination and trip duration."
            />
            <FeatureCard 
              icon={DollarSign}
              title="Budget Tracking"
              description="Keep your spending in check with our simple expense tracker and budget overview."
            />
            <FeatureCard 
              icon={Plane}
              title="Centralized Hub"
              description="All your plans, documents, and notes in one organized place, accessible anytime, anywhere."
            />
          </div>
        </div>
      </section>

      {/* Testimonials Section */}
      <section className="py-16 md:py-24 bg-slate-50">
        <div className="container mx-auto px-4">
          <div className="text-center mb-12">
            <h2 className="text-3xl font-bold tracking-tight">Loved by Students Worldwide</h2>
          </div>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            <TestimonialCard 
              quote="This app was a lifesaver for my backpacking trip through Europe. The AI suggestions were spot on and saved me so much money!"
              author="Jessica L."
              role="Exchange Student, Spain"
            />
            <TestimonialCard 
              quote="Finally, a travel app that understands a student's budget. The expense tracker is simple but powerful."
              author="Mike R."
              role="University of California"
            />
            <TestimonialCard 
              quote="I used Student Voyager to plan a weekend trip with friends. It made organizing everything so easy and stress-free."
              author="Chloe T."
              role="Gap Year Traveler"
            />
          </div>
        </div>
      </section>

      {/* Final CTA Section */}
      <section className="py-20 bg-white">
        <div className="container mx-auto px-4 text-center">
          <h2 className="text-3xl font-bold tracking-tight text-slate-900 mb-4">Ready for Your Next Adventure?</h2>
          <p className="text-slate-600 mb-8 max-w-xl mx-auto">Sign up for free and start planning your dream student trip today. Your journey awaits!</p>
          <Link href={isLoggedIn ? createPageUrl("Home") : createPageUrl("login")}>
            <Button size="lg">
              Get Started for Free
              <ArrowRight className="h-5 w-5 ml-2" />
            </Button>
          </Link>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-slate-800 text-white py-8">
        <div className="container mx-auto px-4 text-center text-sm">
          <p>&copy; {new Date().getFullYear()} Student Voyager. All rights reserved.</p>
        </div>
      </footer>
    </div>
  );
}
Trip Details
import React, { useState, useEffect, useCallback } from "react";
import { useSearchParams } from "next/navigation";
import { Trip } from "@/entities/Trip";
import { ItineraryItem } from "@/entities/ItineraryItem";
import { PackingListItem } from "@/entities/PackingListItem";
import { Expense } from "@/entities/Expense";
import useAppLevelAuth from "@/hooks/useAppLevelAuth";
import { useToast } from "@/components/ui/use-toast";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Calendar, Backpack, DollarSign, ArrowLeft } from "lucide-react";
import { format, parseISO } from "date-fns";
import Link from "next/link";
import { createPageUrl } from "@/utils";
import { Button } from "@/components/ui/button";

import ItineraryView from "../components/itinerary/ItineraryView";
import PackingListView from "../components/packing/PackingListView";
import ExpenseView from "../components/expenses/ExpenseView";
import AIAssistant from "../components/ai/AIAssistant";

export default function TripDetailsPage() {
  const { isLoggedIn } = useAppLevelAuth();
  const searchParams = useSearchParams();
  const { toast } = useToast();
  const tripId = searchParams.get("id");

  const [trip, setTrip] = useState<any | null>(null);
  const [itineraryItems, setItineraryItems] = useState<any[]>([]);
  const [packingListItems, setPackingListItems] = useState<any[]>([]);
  const [expenses, setExpenses] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);

  const loadTripData = useCallback(async () => {
    if (!tripId || !isLoggedIn) return;
    setLoading(true);
    try {
      const [tripData, itineraryData, packingData, expenseData] = await Promise.all([
        Trip.get(tripId),
        ItineraryItem.filter({ tripId }, "date:asc"),
        PackingListItem.filter({ tripId }, "createdAt:asc"),
        Expense.filter({ tripId }, "date:desc"),
      ]);
      setTrip(tripData);
      setItineraryItems(itineraryData);
      setPackingListItems(packingData);
      console.log('Expenses ' ,expenses)
      setExpenses(expenseData);
    } catch (error) {
      console.error("Failed to load trip details:", error);
      toast({
        title: "Error",
        description: "Could not load trip details.",
        variant: "destructive",
      });
    } finally {
      setLoading(false);
    }
  }, [tripId, isLoggedIn, toast]);

  useEffect(() => {
    loadTripData();
  }, [loadTripData]);

  if (loading) {
    return (
      <div className="space-y-6">
        <div className="h-8 bg-slate-200 rounded w-1/4 pulse-loader"></div>
        <div className="h-12 bg-slate-200 rounded w-1/2 pulse-loader"></div>
        <div className="h-48 bg-slate-200 rounded-lg pulse-loader"></div>
        <div className="h-64 bg-slate-200 rounded-lg pulse-loader"></div>
      </div>
    );
  }

  if (!trip) {
    return (
      <div className="text-center py-20">
        <h2 className="text-xl font-bold">Trip not found</h2>
        <p className="text-slate-600">The requested trip could not be found.</p>
        <Link href={createPageUrl("Home")}>
          <Button className="mt-4">Back to My Trips</Button>
        </Link>
      </div>
    );
  }

  return (
    <div className="space-y-6">
      <div>
        <Link href={createPageUrl("Home")} className="inline-flex items-center gap-2 text-sm text-slate-600 hover:text-slate-800 mb-4">
          <ArrowLeft className="h-4 w-4" />
          Back to all trips
        </Link>
        <h1 className="text-4xl font-extrabold text-slate-800">{trip.destination}</h1>
        <p className="text-lg text-slate-500 mt-2">
          {format(parseISO(trip.startDate), "MMMM d, yyyy")} - {format(parseISO(trip.endDate), "MMMM d, yyyy")}
        </p>
      </div>

      <Tabs defaultValue="itinerary" className="w-full">
        <TabsList className="grid w-full grid-cols-3">
          <TabsTrigger value="itinerary"><Calendar className="h-4 w-4 mr-2" />Itinerary</TabsTrigger>
          <TabsTrigger value="packing-list"><Backpack className="h-4 w-4 mr-2" />Packing List</TabsTrigger>
          <TabsTrigger value="expenses"><DollarSign className="h-4 w-4 mr-2" />Expenses</TabsTrigger>
        </TabsList>
        <TabsContent value="itinerary" className="mt-6">
          <ItineraryView trip={trip} initialItems={itineraryItems} onItemsChange={setItineraryItems} />
        </TabsContent>
        <TabsContent value="packing-list" className="mt-6">
          <PackingListView trip={trip} initialItems={packingListItems} onItemsChange={setPackingListItems} />
        </TabsContent>
        <TabsContent value="expenses" className="mt-6">
          <ExpenseView trip={trip} initialItems={expenses} onItemsChange={setExpenses} />
        </TabsContent>
      </Tabs>
      
      <AIAssistant
        trip={trip}
        itineraryItems={itineraryItems}
        packingListItems={packingListItems}
        expenses={expenses}
        onItineraryChange={setItineraryItems}
        onPackingListChange={setPackingListItems}
        onExpenseChange={setExpenses}
      />
    </div>
  );
}
Components
AI Assistant
import React from "react";
import {
  useCopilotAction,
  useCopilotReadable,
  useCopilotChatHeadless,
} from "@copilotkit/react-core";
import { ItineraryItem } from "@/entities/ItineraryItem";
import { PackingListItem } from "@/entities/PackingListItem";
import { Expense } from "@/entities/Expense";
import { InvokeLLM } from "@/integrations/Core";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import { ScrollArea } from "@/components/ui/scroll-area";
import { Bot, Send, Plus, Sparkles } from "lucide-react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import ReactMarkdown from "react-markdown";
import { useToast } from "@/components/ui/use-toast";
import { useState } from "react"; 

interface AIAssistantProps {
  trip: any;
  itineraryItems: any[];
  packingListItems: any[];
  expenses: any[];
  onItineraryChange: (items: any[]) => void;
  onPackingListChange: (items: any[]) => void;
  onExpenseChange: (items: any[]) => void;
}

const AIAssistant: React.FC<AIAssistantProps> = ({
  trip,
  itineraryItems,
  packingListItems,
  expenses,
  onItineraryChange,
  onPackingListChange,
  onExpenseChange,
}) => {
  const { toast } = useToast();

  useCopilotReadable({
    description: "The current trip details, including destination, start date, and end date.",
    value: trip,
  });

  useCopilotReadable({
    description: "The current itinerary for the trip.",
    value: itineraryItems,
  });

  useCopilotReadable({
    description: "The current packing list for the trip.",
    value: packingListItems,
  });
  
  useCopilotReadable({
    description: "The current expenses for the trip.",
    value: expenses,
  });

  useCopilotAction({
    name: "addItineraryItem",
    description: "Add an item to the trip itinerary.",
    parameters: [
      { name: "title", type: "string", description: "Title of the event." },
      { name: "date", type: "string", description: "Date of the event in YYYY-MM-DD format. Must be within the trip's start and end dates." },
      { name: "startTime", type: "string", description: "Start time, e.g., '10:00'", optional: true },
      { name: "endTime", type: "string", description: "End time, e.g., '13:00'", optional: true },
      { name: "category", type: "string", enum: ["activity", "accommodation", "transportation", "food", "other"], description: "Category of the item." },
      { name: "location", type: "string", description: "Location of the event.", optional: true },
      { name: "description", type: "string", description: "Description of the event.", optional: true },
    ],
    handler: async (args) => {
      const newItem = await ItineraryItem.create({ ...args, tripId: trip.id });
      onItineraryChange([...itineraryItems, newItem]);
      toast({ title: "Success", description: `Added "${args.title}" to itinerary.` });
    },
  });

  useCopilotAction({
    name: "addPackingListItem",
    description: "Add an item to the packing list.",
    parameters: [
      { name: "itemName", type: "string", description: "Name of the item to pack." },
      { name: "category", type: "string", enum: ["clothing", "toiletries", "documents", "electronics", "essentials", "other"], description: "Category of the item.", optional: true },
    ],
    handler: async (args) => {
      const newItem = await PackingListItem.create({ ...args, tripId: trip.id, category: args.category || 'other' });
      onPackingListChange([...packingListItems, newItem]);
      toast({ title: "Success", description: `Added "${args.itemName}" to packing list.` });
    },
  });
  
  useCopilotAction({
    name: "addExpense",
    description: "Add an expense to the trip.",
    parameters: [
      { name: "title", type: "string", description: "Title of the expense." },
      { name: "amount", type: "number", description: "Amount of the expense." },
      { name: "date", type: "string", description: "Date of the expense in YYYY-MM-DD format. Must be within the trip's start and end dates." },
      { name: "category", type: "string", enum: ["food", "transport", "accommodation", "activities", "shopping", "other"], description: "Category of the expense." },
    ],
    handler: async (args) => {
      const newExpense = await Expense.create({ ...args, tripId: trip.id });
      onExpenseChange([...expenses, newExpense]);
      toast({ title: "Success", description: `Added expense: "${args.title}".` });
    },
  });

  useCopilotAction({
    name: "suggestPackingList",
    description: "Suggest a packing list based on the trip destination, duration, and planned activities.",
    parameters: [
      { name: "additionalContext", type: "string", description: "Any additional context, like planned activities or weather.", optional: true },
    ],
    handler: async ({ additionalContext }) => {
      const duration = Math.ceil((new Date(trip.endDate).getTime() - new Date(trip.startDate).getTime()) / (1000 * 60 * 60 * 24)) + 1;
      const prompt = `You are a travel planner for students. Suggest a comprehensive, budget-friendly packing list for a ${duration}-day trip to ${trip.destination}. 
      The trip is from ${trip.startDate} to ${trip.endDate}.
      ${additionalContext ? `Consider these user notes: ${additionalContext}.` : ''}
      Group the items by category. The available categories are: "clothing", "toiletries", "documents", "electronics", "essentials", "other".
      Return a JSON object with a single key "packing_list" which is an array of objects, each with "itemName" and "category".`;
      
      const result = await InvokeLLM({
        prompt,
        response_json_schema: {
          type: "object",
          properties: {
            packing_list: {
              type: "array",
              items: {
                type: "object",
                properties: {
                  itemName: { type: "string" },
                  category: { type: "string", enum: ["clothing", "toiletries", "documents", "electronics", "essentials", "other"] },
                },
                required: ["itemName", "category"],
              },
            },
          },
        },
      });
      return result.packing_list;
    },
    render: ({ status, result, onInProgress }) => {
      if (status === "executing") return <div className="p-4 text-slate-600">Generating a packing list...</div>;
      if (!result) return null;

      const handleAddAll = async () => {
        onInProgress("Adding items to your packing list...");
        const newItems = [];
        for (const item of result) {
          const newItem = await PackingListItem.create({
            tripId: trip.id,
            itemName: item.itemName,
            category: item.category,
          });
          newItems.push(newItem);
        }
        onPackingListChange([...packingListItems, ...newItems]);
        toast({ title: "Success", description: `Added ${result.length} items to your packing list.` });
      };

      const itemsByCategory = (result || []).reduce((acc: any, item: any) => {
        (acc[item.category] = acc[item.category] || []).push(item);
        return acc;
      }, {});

      return (
        <Card className="bg-green-50 border-green-200">
          <CardHeader>
            <CardTitle className="text-base">Suggested Packing List</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3 text-sm">
            {Object.entries(itemsByCategory).map(([category, items]) => (
              <div key={category}>
                <h4 className="font-semibold capitalize mb-1">{category}</h4>
                <ul className="list-disc list-inside text-slate-700 space-y-1">
                  {(items as any[]).map((item: any, index: number) => (
                    <li key={index}>{item.itemName}</li>
                  ))}
                </ul>
              </div>
            ))}
            <Button size="sm" className="w-full mt-4" onClick={handleAddAll}>
              <Plus className="h-4 w-4 mr-2" /> Add All to My List
            </Button>
          </CardContent>
        </Card>
      );
    },
  });

  useCopilotAction({
    name: "suggestActivities",
    description: "Suggest activities for the trip based on the destination and user interests.",
    parameters: [
      { name: "interests", type: "string", description: "Comma-separated list of interests, e.g., 'history, food, art'." },
    ],
    handler: async ({ interests }) => {
      const prompt = `You are a travel planner for students. Suggest 3-5 budget-friendly activities for a trip to ${trip.destination}. The trip is from ${trip.startDate} to ${trip.endDate}. The student is interested in ${interests}. For each activity, provide a title, a brief description, and a suggested category ("activity", "food", etc.).`;
      const result = await InvokeLLM({
        prompt,
        response_json_schema: {
          type: "object",
          properties: {
            suggestions: {
              type: "array",
              items: {
                type: "object",
                properties: {
                  title: { type: "string" },
                  description: { type: "string" },
                  category: { type: "string", enum: ["activity", "food", "other"] },
                },
              },
            },
          },
        },
      });
      return result.suggestions;
    },
    render: ({ status, result }) => {
      if (status === "executing") return <div className="p-4 text-slate-600">Thinking of cool activities...</div>;
      if (!result) return null;
      return (
        <Card className="bg-blue-50 border-blue-200">
          <CardHeader>
            <CardTitle className="text-base">Activity Suggestions for {trip.destination}</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3">
            {(result || []).map((suggestion: any, index: number) => (
              <div key={index} className="p-3 bg-white rounded-md border flex items-start justify-between gap-2">
                <div className="flex-1">
                  <p className="font-semibold">{suggestion.title}</p>
                  <p className="text-sm text-slate-600">{suggestion.description}</p>
                </div>
                <Button size="sm" variant="outline" onClick={async () => {
                  const date = trip.startDate; // default to first day
                  const newItem = await ItineraryItem.create({ title: suggestion.title, description: suggestion.description, category: suggestion.category, date, tripId: trip.id });
                  onItineraryChange([...itineraryItems, newItem]);
                  toast({ title: "Success", description: `Added "${suggestion.title}" to itinerary.` });
                }}>
                  <Plus className="h-4 w-4 mr-2" /> Add
                </Button>
              </div>
            ))}
          </CardContent>
        </Card>
      );
    },
  });

  const [input, setInput] = useState<string>('');
  const { messages, sendMessage, isLoading } = useCopilotChatHeadless();

  return (
    <div className="hidden md:block">
      <Card className="fixed bottom-8 right-8 w-96 h-[600px] flex flex-col shadow-2xl rounded-xl z-50 border-blue-200 border-2">
        <CardHeader className="bg-gradient-to-br from-blue-600 to-indigo-700 text-white rounded-t-lg">
          <CardTitle className="flex items-center gap-2 text-lg"><Sparkles className="h-5 w-5" /> AI Trip Assistant</CardTitle>
        </CardHeader>
        <CardContent className="flex-1 flex flex-col p-0 overflow-hidden">
          <ScrollArea className="flex-1">
            <div className="p-4 space-y-4">
              {messages.map((msg, i) => (
                <div key={i} className={`flex items-start gap-3 ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                  {msg.role === 'assistant' && <Bot className="h-6 w-6 text-blue-600 flex-shrink-0" />}
                  <div className={`max-w-[85%] p-3 rounded-xl break-words ${msg.role === 'user' ? 'bg-blue-600 text-white' : 'bg-slate-100 text-slate-800'}`}>
                    {msg.content && <ReactMarkdown>{msg.content}</ReactMarkdown>}
                    {msg.generativeUI && msg.generativeUI()}
                  </div>
                </div>
              ))}
              {isLoading && (
                 <div className="flex items-start gap-3 justify-start">
                   <Bot className="h-6 w-6 text-blue-600 flex-shrink-0" />
                   <div className="p-3 rounded-xl bg-slate-100 text-slate-800">
                     <div className="flex items-center gap-2 text-sm text-slate-500">
                        <div className="animate-spin rounded-full h-4 w-4 border-b-2 border-slate-500"></div>
                        <span>Thinking...</span>
                     </div>
                   </div>
                 </div>
              )}
            </div>
          </ScrollArea>
          <div className="p-4 border-t bg-white">
            <div className="relative">
              <Textarea
                value={input}
                onChange={(e) => setInput(e.target.value)}
                placeholder="Ask me to plan your trip..."
                onKeyDown={(e) => {
                  if (e.key === 'Enter' && !e.shiftKey) {
                    e.preventDefault();
                    sendMessage({ id: Date.now().toString(), role: "user", content: input });
                  }
                }}
                rows={1}
                className="resize-none pr-12"
              />
              <Button size="icon" onClick={() => sendMessage({ id: Date.now().toString(), role: "user", content: input })} disabled={isLoading || !input.trim()} className="absolute right-2 bottom-2 h-8 w-8">
                <Send className="h-4 w-4" />
              </Button>
            </div>
          </div>
        </CardContent>
      </Card>
    </div>
  );
};
Data picker
import * as React from "react";
import { format } from "date-fns";
import { Calendar as CalendarIcon } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Calendar } from "@/components/ui/calendar";
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from "@/components/ui/popover";

interface DatePickerProps {
  value: string;
  onChange: (date: string) => void;
  placeholder?: string;
  className?: string;
}

export default function DatePicker({ value, onChange, placeholder = "Select a date", className }: DatePickerProps) {
  const [open, setOpen] = React.useState(false);
  
  const selectedDate = value ? new Date(value + 'T00:00:00') : undefined;
  const isValidDate = selectedDate && !isNaN(selectedDate.getTime());

  return (
    <Popover open={open} onOpenChange={setOpen}>
      <PopoverTrigger asChild>
        <Button
          variant={"outline"}
          className={`w-full justify-start text-left font-normal ${!value ? "text-muted-foreground" : ""} ${className}`}
        >
          <CalendarIcon className="mr-2 h-4 w-4" />
          {isValidDate ? format(selectedDate, "PPP") : <span>{placeholder}</span>}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-auto p-0">
        <Calendar
          mode="single"
          selected={isValidDate ? selectedDate : undefined}
          onSelect={(date) => {
            if (date) {
              onChange(format(date, "yyyy-MM-dd"));
            }
            setOpen(false);
          }}
          initialFocus
        />
      </PopoverContent>
    </Popover>
  );
}
Expense View
import React, { useState, useMemo } from "react";
import { Expense } from "@/entities/Expense";
import { Button } from "@/components/ui/button";
import { Plus, Trash2 } from "lucide-react";
import { Input } from "@/components/ui/input";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { useToast } from "@/components/ui/use-toast";
import { format, parseISO } from "date-fns";
import DatePicker from "../common/DatePicker";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Progress } from "@/components/ui/progress";

export default function ExpenseView({ trip, initialItems, onItemsChange }: { trip: any, initialItems: any[], onItemsChange: (items: any[]) => void }) {
  const { toast } = useToast();
  const [newExpense, setNewExpense] = useState({ title: "", amount: "", category: "other", date: format(new Date(), "yyyy-MM-dd") });

  const handleAddExpense = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!newExpense.title.trim() || !newExpense.amount) return;
    try {
      const newItem = await Expense.create({
        tripId: trip.id,
        title: newExpense.title,
        amount: Number(newExpense.amount),
        category: newExpense.category,
        date: newExpense.date,
      });
      onItemsChange([...initialItems, newItem]);
      setNewExpense({ title: "", amount: "", category: "other", date: format(new Date(), "yyyy-MM-dd") });
    } catch (error) {
      toast({ title: "Error", description: "Could not add expense.", variant: "destructive" });
    }
  };

  const handleDelete = async (id: string) => {
    try {
      await Expense.delete(id);
      onItemsChange(initialItems.filter(i => i.id !== id));
    } catch (error) {
      toast({ title: "Error", description: "Could not delete expense.", variant: "destructive" });
    }
  };

  const totalSpent = useMemo(() => {
    return initialItems.reduce((sum, item) => sum + item.amount, 0);
  }, [initialItems]);

  const budgetProgress = trip.budget > 0 ? (totalSpent / trip.budget) * 100 : 0;

  return (
    <div>
      <h2 className="text-2xl font-bold mb-6">Expense Tracker</h2>

      {trip.budget > 0 && (
        <Card className="mb-6">
          <CardHeader>
            <CardTitle>Budget Overview</CardTitle>
          </CardHeader>
          <CardContent>
            <div className="flex justify-between items-baseline mb-2">
              <span className="text-2xl font-bold text-slate-800">${totalSpent.toFixed(2)}</span>
              <span className="text-slate-500">of ${trip.budget.toFixed(2)}</span>
            </div>
            <Progress value={budgetProgress} />
            <p className="text-sm text-slate-600 mt-2">
              {budgetProgress > 100
                ? `You are $${(totalSpent - trip.budget).toFixed(2)} over budget.`
                : `You have $${(trip.budget - totalSpent).toFixed(2)} remaining.`}
            </p>
          </CardContent>
        </Card>
      )}

      <Card>
        <CardHeader>
          <CardTitle>Add New Expense</CardTitle>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleAddExpense} className="grid grid-cols-1 md:grid-cols-5 gap-2 items-end">
            <Input placeholder="Expense title" value={newExpense.title} onChange={(e) => setNewExpense(p => ({ ...p, title: e.target.value }))} className="md:col-span-2" />
            <Input type="number" placeholder="Amount" value={newExpense.amount} onChange={(e) => setNewExpense(p => ({ ...p, amount: e.target.value }))} />
            <Select value={newExpense.category} onValueChange={(v) => setNewExpense(p => ({ ...p, category: v }))}>
              <SelectTrigger><SelectValue /></SelectTrigger>
              <SelectContent>
                <SelectItem value="food">Food</SelectItem>
                <SelectItem value="transport">Transport</SelectItem>
                <SelectItem value="accommodation">Accommodation</SelectItem>
                <SelectItem value="activities">Activities</SelectItem>
                <SelectItem value="shopping">Shopping</SelectItem>
                <SelectItem value="other">Other</SelectItem>
              </SelectContent>
            </Select>
            <Button type="submit"><Plus className="h-4 w-4 mr-2" /> Add</Button>
          </form>
        </CardContent>
      </Card>

      <div className="mt-6 space-y-2">
        {initialItems.map(item => (
          <div key={item.id} className="flex items-center gap-4 p-3 bg-white rounded-md shadow-sm">
            <div className="flex-1">
              <p className="font-medium">{item.title}</p>
              <p className="text-sm text-slate-500">{format(parseISO(item.date), "MMM d, yyyy")} - <span className="capitalize">{item.category}</span></p>
            </div>
            <p className="font-semibold">${item.amount.toFixed(2)}</p>
            <Button variant="ghost" size="icon" onClick={() => handleDelete(item.id)}>
              <Trash2 className="h-4 w-4 text-slate-500" />
            </Button>
          </div>
        ))}
      </div>
    </div>
  );
}
Itinerary form
import React, { useState, useEffect } from "react";
import { ItineraryItem } from "@/entities/ItineraryItem";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogFooter } from "@/components/ui/dialog";
import { useToast } from "@/components/ui/use-toast";
import DatePicker from "../common/DatePicker";

interface ItineraryFormProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;
  onSuccess: (item: any) => void;
  editingItem: any | null;
  tripId: string;
}

export default function ItineraryForm({ open, onOpenChange, onSuccess, editingItem, tripId }: ItineraryFormProps) {
  const { toast } = useToast();
  const [formData, setFormData] = useState({
    title: "",
    date: "",
    startTime: "",
    endTime: "",
    category: "",
    description: "",
    location: "",
    bookingConfirmation: "",
  });
  const [isSaving, setIsSaving] = useState(false);

  useEffect(() => {
    if (editingItem) {
      setFormData({
        title: editingItem.title || "",
        date: editingItem.date || "",
        startTime: editingItem.startTime || "",
        endTime: editingItem.endTime || "",
        category: editingItem.category || "",
        description: editingItem.description || "",
        location: editingItem.location || "",
        bookingConfirmation: editingItem.bookingConfirmation || "",
      });
    } else {
      setFormData({
        title: "",
        date: "",
        startTime: "",
        endTime: "",
        category: "",
        description: "",
        location: "",
        bookingConfirmation: "",
      });
    }
  }, [editingItem, open]);

  const handleChange = (field: string, value: string) => {
    setFormData(prev => ({ ...prev, [field]: value }));
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsSaving(true);
    try {
      const dataToSave = { ...formData, tripId };
      let result;
      if (editingItem) {
        result = await ItineraryItem.update(editingItem.id, dataToSave);
        result = { ...editingItem, ...dataToSave };
      } else {
        result = await ItineraryItem.create(dataToSave);
      }
      onSuccess(result);
      toast({ title: "Success", description: "Itinerary item saved." });
    } catch (error) {
      toast({ title: "Error", description: "Could not save item.", variant: "destructive" });
    } finally {
      setIsSaving(false);
    }
  };

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>{editingItem ? "Edit" : "Add"} Itinerary Item</DialogTitle>
        </DialogHeader>
        <form onSubmit={handleSubmit}>
          <div className="grid gap-4 py-4">
            <div className="space-y-2">
              <Label htmlFor="title">Title</Label>
              <Input id="title" value={formData.title} onChange={(e) => handleChange("title", e.target.value)} required />
            </div>
            <div className="grid grid-cols-2 gap-4">
              <div className="space-y-2">
                <Label htmlFor="date">Date</Label>
                <DatePicker value={formData.date} onChange={(d) => handleChange("date", d)} />
              </div>
              <div className="space-y-2">
                <Label htmlFor="category">Category</Label>
                <Select value={formData.category} onValueChange={(v) => handleChange("category", v)}>
                  <SelectTrigger><SelectValue placeholder="Select category" /></SelectTrigger>
                  <SelectContent>
                    <SelectItem value="activity">Activity</SelectItem>
                    <SelectItem value="accommodation">Accommodation</SelectItem>
                    <SelectItem value="transportation">Transportation</SelectItem>
                    <SelectItem value="food">Food</SelectItem>
                    <SelectItem value="other">Other</SelectItem>
                  </SelectContent>
                </Select>
              </div>
            </div>
            <div className="grid grid-cols-2 gap-4">
              <div className="space-y-2">
                <Label htmlFor="startTime">Start Time</Label>
                <Input id="startTime" type="time" value={formData.startTime} onChange={(e) => handleChange("startTime", e.target.value)} />
              </div>
              <div className="space-y-2">
                <Label htmlFor="endTime">End Time</Label>
                <Input id="endTime" type="time" value={formData.endTime} onChange={(e) => handleChange("endTime", e.target.value)} />
              </div>
            </div>
            <div className="space-y-2">
              <Label htmlFor="location">Location</Label>
              <Input id="location" value={formData.location} onChange={(e) => handleChange("location", e.target.value)} />
            </div>
            <div className="space-y-2">
              <Label htmlFor="description">Description</Label>
              <Textarea id="description" value={formData.description} onChange={(e) => handleChange("description", e.target.value)} />
            </div>
          </div>
          <DialogFooter>
            <Button type="submit" disabled={isSaving}>{isSaving ? "Saving..." : "Save"}</Button>
          </DialogFooter>
        </form>
      </DialogContent>
    </Dialog>
  );
}
Itinerary View

import React, { useState, useMemo } from "react";
import { ItineraryItem } from "@/entities/ItineraryItem";
import { Button } from "@/components/ui/button";
import { Plus, Activity, Hotel, Plane, Utensils, MoreHorizontal, Edit, Trash2 } from "lucide-react";
import { format, parseISO } from "date-fns";
import { groupBy } from "lodash";
import ItineraryForm from "./ItineraryForm";
import { useToast } from "@/components/ui/use-toast";
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
  AlertDialogTrigger,
} from "@/components/ui/alert-dialog";
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";

const categoryIcons = {
  activity: <Activity className="h-5 w-5 text-purple-500" />,
  accommodation: <Hotel className="h-5 w-5 text-blue-500" />,
  transportation: <Plane className="h-5 w-5 text-green-500" />,
  food: <Utensils className="h-5 w-5 text-orange-500" />,
  other: <MoreHorizontal className="h-5 w-5 text-slate-500" />,
};

export default function ItineraryView({ trip, initialItems, onItemsChange }: { trip: any, initialItems: any[], onItemsChange: (items: any[]) => void }) {
  const { toast } = useToast();
  const [isFormOpen, setIsFormOpen] = useState(false);
  const [editingItem, setEditingItem] = useState<any | null>(null);

  const itemsByDate = useMemo(() => {
    return groupBy(initialItems, item => format(parseISO(item.date), "yyyy-MM-dd"));
  }, [initialItems]);

  const handleFormSuccess = (item: any) => {
    if (editingItem) {
      onItemsChange(initialItems.map(i => i.id === item.id ? item : i));
    } else {
      onItemsChange([...initialItems, item]);
    }
    setIsFormOpen(false);
    setEditingItem(null);
  };

  const handleEdit = (item: any) => {
    setEditingItem(item);
    setIsFormOpen(true);
  };

  const handleDelete = async (id: string) => {
    try {
      await ItineraryItem.delete(id);
      onItemsChange(initialItems.filter(i => i.id !== id));
      toast({ title: "Success", description: "Itinerary item deleted." });
    } catch (error) {
      toast({ title: "Error", description: "Could not delete item.", variant: "destructive" });
    }
  };

  return (
    <div>
      <div className="flex justify-between items-center mb-6">
        <h2 className="text-2xl font-bold">Trip Itinerary</h2>
        <Button onClick={() => { setEditingItem(null); setIsFormOpen(true); }}>
          <Plus className="h-4 w-4 mr-2" /> Add Item
        </Button>
      </div>

      <div className="space-y-8">
        {Object.keys(itemsByDate).sort().map(date => (
          <div key={date}>
            <h3 className="text-lg font-semibold mb-4 pb-2 border-b">
              {format(parseISO(date), "EEEE, MMMM d")}
            </h3>
            <div className="space-y-4">
              {itemsByDate[date].map(item => (
                <div key={item.id} className="flex gap-4 p-4 rounded-lg bg-white shadow-sm">
                  <div className="pt-1">{categoryIcons[item.category as keyof typeof categoryIcons]}</div>
                  <div className="flex-1">
                    <p className="font-semibold">{item.title}</p>
                    <p className="text-sm text-slate-500">
                      {item.startTime}{item.endTime && ` - ${item.endTime}`}
                    </p>
                    {item.location && <p className="text-sm text-slate-500">Location: {item.location}</p>}
                    {item.description && <p className="text-sm mt-2">{item.description}</p>}
                  </div>
                  <div>
                    <DropdownMenu>
                      <DropdownMenuTrigger asChild>
                        <Button variant="ghost" size="icon"><MoreHorizontal className="h-4 w-4" /></Button>
                      </DropdownMenuTrigger>
                      <DropdownMenuContent align="end">
                        <DropdownMenuItem onClick={() => handleEdit(item)}><Edit className="mr-2 h-4 w-4" />Edit</DropdownMenuItem>
                        <AlertDialog>
                          <AlertDialogTrigger asChild>
                            <DropdownMenuItem onSelect={(e) => e.preventDefault()} className="text-red-600"><Trash2 className="mr-2 h-4 w-4" />Delete</DropdownMenuItem>
                          </AlertDialogTrigger>
                          <AlertDialogContent>
                            <AlertDialogHeader>
                              <AlertDialogTitle>Delete Itinerary Item?</AlertDialogTitle>
                              <AlertDialogDescription>
                                This will permanently delete "{item.title}".
                              </AlertDialogDescription>
                            </AlertDialogHeader>
                            <AlertDialogFooter>
                              <AlertDialogCancel>Cancel</AlertDialogCancel>
                              <AlertDialogAction onClick={() => handleDelete(item.id)}>Delete</AlertDialogAction>
                            </AlertDialogFooter>
                          </AlertDialogContent>
                        </AlertDialog>
                      </DropdownMenuContent>
                    </DropdownMenu>
                  </div>
                </div>
              ))}
            </div>
          </div>
        ))}
      </div>

      <ItineraryForm
        open={isFormOpen}
        onOpenChange={setIsFormOpen}
        onSuccess={handleFormSuccess}
        editingItem={editingItem}
        tripId={trip.id}
      />
    </div>
  );
}
Packing View List
import React, { useState, useMemo } from "react";
import { PackingListItem } from "@/entities/PackingListItem";
import { Button } from "@/components/ui/button";
import { Plus, Trash2 } from "lucide-react";
import { Input } from "@/components/ui/input";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Checkbox } from "@/components/ui/checkbox";
import { useToast } from "@/components/ui/use-toast";
import { groupBy } from "lodash";
import { Progress } from "@/components/ui/progress";

export default function PackingListView({ trip, initialItems, onItemsChange }: { trip: any, initialItems: any[], onItemsChange: (items: any[]) => void }) {
  const { toast } = useToast();
  const [newItemName, setNewItemName] = useState("");
  const [newItemCategory, setNewItemCategory] = useState("other");

  const handleAddItem = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!newItemName.trim()) return;
    try {
      const newItem = await PackingListItem.create({
        tripId: trip.id,
        itemName: newItemName,
        category: newItemCategory,
      });
      onItemsChange([...initialItems, newItem]);
      setNewItemName("");
    } catch (error) {
      toast({ title: "Error", description: "Could not add item.", variant: "destructive" });
    }
  };

  const handleTogglePacked = async (item: any) => {
    try {
      const updatedItem = await PackingListItem.update(item.id, { packed: !item.packed });
      onItemsChange(initialItems.map(i => i.id === item.id ? { ...i, packed: !item.packed } : i));
    } catch (error) {
      toast({ title: "Error", description: "Could not update item.", variant: "destructive" });
    }
  };

  const handleDelete = async (id: string) => {
    try {
      await PackingListItem.delete(id);
      onItemsChange(initialItems.filter(i => i.id !== id));
    } catch (error) {
      toast({ title: "Error", description: "Could not delete item.", variant: "destructive" });
    }
  };

  const itemsByCategory = useMemo(() => {
    return groupBy(initialItems, 'category');
  }, [initialItems]);

  const packedCount = initialItems.filter(i => i.packed).length;
  const totalCount = initialItems.length;
  const progress = totalCount > 0 ? (packedCount / totalCount) * 100 : 0;

  return (
    <div>
      <h2 className="text-2xl font-bold mb-2">Packing List</h2>
      <div className="mb-6">
        <div className="flex justify-between items-center mb-2">
          <span className="text-sm text-slate-600">Packing Progress</span>
          <span className="text-sm font-medium">{packedCount} / {totalCount} items</span>
        </div>
        <Progress value={progress} className="w-full" />
      </div>

      <form onSubmit={handleAddItem} className="flex gap-2 mb-6">
        <Input
          placeholder="Add new item..."
          value={newItemName}
          onChange={(e) => setNewItemName(e.target.value)}
        />
        <Select value={newItemCategory} onValueChange={setNewItemCategory}>
          <SelectTrigger className="w-[180px]"><SelectValue /></SelectTrigger>
          <SelectContent>
            <SelectItem value="clothing">Clothing</SelectItem>
            <SelectItem value="toiletries">Toiletries</SelectItem>
            <SelectItem value="documents">Documents</SelectItem>
            <SelectItem value="electronics">Electronics</SelectItem>
            <SelectItem value="essentials">Essentials</SelectItem>
            <SelectItem value="other">Other</SelectItem>
          </SelectContent>
        </Select>
        <Button type="submit"><Plus className="h-4 w-4" /></Button>
      </form>

      <div className="space-y-6">
        {Object.keys(itemsByCategory).map(category => (
          <div key={category}>
            <h3 className="text-lg font-semibold capitalize mb-2">{category}</h3>
            <div className="space-y-2">
              {itemsByCategory[category].map(item => (
                <div key={item.id} className="flex items-center gap-4 p-3 bg-white rounded-md shadow-sm">
                  <Checkbox checked={item.packed} onCheckedChange={() => handleTogglePacked(item)} />
                  <span className={`flex-1 ${item.packed ? 'line-through text-slate-500' : ''}`}>{item.itemName}</span>
                  <Button variant="ghost" size="icon" onClick={() => handleDelete(item.id)}>
                    <Trash2 className="h-4 w-4 text-slate-500" />
                  </Button>
                </div>
              ))}
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
Trip Card
import React from "react";
import Link from "next/link";
import { createPageUrl } from "@/utils";
import { Card, CardContent, CardFooter, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Calendar, Edit, Trash2, ArrowRight } from "lucide-react";
import { format, differenceInDays, parseISO } from "date-fns";
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
  AlertDialogTrigger,
} from "@/components/ui/alert-dialog";

interface TripCardProps {
  trip: any;
  onEdit: (trip: any) => void;
  onDelete: (id: string) => void;
}

export default function TripCard({ trip, onEdit, onDelete }: TripCardProps) {
  const duration = differenceInDays(parseISO(trip.endDate), parseISO(trip.startDate)) + 1;

  return (
    <Card className="flex flex-col h-full overflow-hidden transition-all hover:shadow-lg">
      <CardHeader className="p-0">
        <div className="aspect-video overflow-hidden">
          <img
            src={trip.coverImageUrl || `https://source.unsplash.com/800x450/?${trip.destination}`}
            alt={trip.destination}
            className="w-full h-full object-cover transition-transform hover:scale-105"
          />
        </div>
      </CardHeader>
      <CardContent className="p-6 flex-1">
        <CardTitle className="text-xl font-bold text-slate-800 mb-2">{trip.destination}</CardTitle>
        <div className="flex items-center gap-2 text-sm text-slate-500">
          <Calendar className="h-4 w-4" />
          <span>{format(parseISO(trip.startDate), "MMM d, yyyy")} - {format(parseISO(trip.endDate), "MMM d, yyyy")}</span>
        </div>
        <p className="text-sm text-slate-500 mt-1">{duration} {duration > 1 ? 'days' : 'day'}</p>
      </CardContent>
      <CardFooter className="p-6 pt-0 flex justify-between items-center">
        <div className="flex gap-2">
          <Button variant="outline" size="icon" onClick={() => onEdit(trip)}>
            <Edit className="h-4 w-4" />
          </Button>
          <AlertDialog>
            <AlertDialogTrigger asChild>
              <Button variant="destructive" size="icon">
                <Trash2 className="h-4 w-4" />
              </Button>
            </AlertDialogTrigger>
            <AlertDialogContent>
              <AlertDialogHeader>
                <AlertDialogTitle>Are you sure?</AlertDialogTitle>
                <AlertDialogDescription>
                  This will permanently delete your trip to {trip.destination}. This action cannot be undone.
                </AlertDialogDescription>
              </AlertDialogHeader>
              <AlertDialogFooter>
                <AlertDialogCancel>Cancel</AlertDialogCancel>
                <AlertDialogAction onClick={() => onDelete(trip.id)}>Delete</AlertDialogAction>
              </AlertDialogFooter>
            </AlertDialogContent>
          </AlertDialog>
        </div>
        <Link href={createPageUrl("TripDetails", { id: trip.id })}>
          <Button>
            View Details <ArrowRight className="h-4 w-4 ml-2" />
          </Button>
        </Link>
      </CardFooter>
    </Card>
  );
}
Trip Form
import React, { useState, useEffect } from "react";
import { Trip } from "@/entities/Trip";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogFooter,
  DialogDescription,
} from "@/components/ui/dialog";
import { useToast } from "@/components/ui/use-toast";
import DatePicker from "../common/DatePicker";

interface TripFormProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;
  onSuccess: (trip: any) => void;
  editingTrip: any | null;
}

export default function TripForm({ open, onOpenChange, onSuccess, editingTrip }: TripFormProps) {
  const { toast } = useToast();
  const [destination, setDestination] = useState("");
  const [startDate, setStartDate] = useState("");
  const [endDate, setEndDate] = useState("");
  const [budget, setBudget] = useState<number | string>("");
  const [coverImageUrl, setCoverImageUrl] = useState("");
  const [notes, setNotes] = useState("");
  const [isSaving, setIsSaving] = useState(false);

  useEffect(() => {
    if (editingTrip) {
      setDestination(editingTrip.destination || "");
      setStartDate(editingTrip.startDate || "");
      setEndDate(editingTrip.endDate || "");
      setBudget(editingTrip.budget || "");
      setCoverImageUrl(editingTrip.coverImageUrl || "");
      setNotes(editingTrip.notes || "");
    } else {
      // Reset form
      setDestination("");
      setStartDate("");
      setEndDate("");
      setBudget("");
      setCoverImageUrl("");
      setNotes("");
    }
  }, [editingTrip, open]);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsSaving(true);

    const tripData = {
      destination,
      startDate,
      endDate,
      budget: Number(budget) || undefined,
      coverImageUrl,
      notes,
    };

    try {
      let result;
      if (editingTrip) {
        result = await Trip.update(editingTrip.id, tripData);
        result = { ...editingTrip, ...tripData };
        toast({ title: "Success", description: "Trip updated successfully." });
      } else {
        result = await Trip.create(tripData);
        toast({ title: "Success", description: "Trip created successfully." });
      }
      onSuccess(result);
    } catch (error) {
      console.error("Failed to save trip:", error);
      toast({
        title: "Error",
        description: "Could not save the trip.",
        variant: "destructive",
      });
    } finally {
      setIsSaving(false);
    }
  };

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent className="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>{editingTrip ? "Edit Trip" : "Plan a New Trip"}</DialogTitle>
          <DialogDescription>
            Fill in the details for your next adventure.
          </DialogDescription>
        </DialogHeader>
        <form onSubmit={handleSubmit}>
          <div className="grid gap-4 py-4">
            <div className="space-y-2">
              <Label htmlFor="destination">Destination</Label>
              <Input id="destination" value={destination} onChange={(e) => setDestination(e.target.value)} required />
            </div>
            <div className="grid grid-cols-2 gap-4">
              <div className="space-y-2">
                <Label htmlFor="start-date">Start Date</Label>
                <DatePicker value={startDate} onChange={setStartDate} />
              </div>
              <div className="space-y-2">
                <Label htmlFor="end-date">End Date</Label>
                <DatePicker value={endDate} onChange={setEndDate} />
              </div>
            </div>
            <div className="space-y-2">
              <Label htmlFor="budget">Budget ($)</Label>
              <Input id="budget" type="number" value={budget} onChange={(e) => setBudget(e.target.value)} placeholder="e.g., 500" />
            </div>
            <div className="space-y-2">
              <Label htmlFor="cover-image">Cover Image URL</Label>
              <Input id="cover-image" value={coverImageUrl} onChange={(e) => setCoverImageUrl(e.target.value)} placeholder="Optional image link" />
            </div>
            <div className="space-y-2">
              <Label htmlFor="notes">Notes</Label>
              <Textarea id="notes" value={notes} onChange={(e) => setNotes(e.target.value)} placeholder="Any important notes..." />
            </div>
          </div>
          <DialogFooter>
            <Button type="submit" disabled={isSaving}>
              {isSaving ? "Saving..." : "Save Trip"}
            </Button>
          </DialogFooter>
        </form>
      </DialogContent>
    </Dialog>
  );
}
Trip List

import React from "react";
import TripCard from "./TripCard";
import { Home } from "lucide-react";

interface TripsListProps {
  trips: any[];
  loading: boolean;
  onEdit: (trip: any) => void;
  onDelete: (id: string) => void;
}

export default function TripsList({ trips, loading, onEdit, onDelete }: TripsListProps) {
  if (loading) {
    return (
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        {[...Array(3)].map((_, i) => (
          <div key={i} className="bg-white rounded-lg shadow-md p-4 space-y-4">
            <div className="h-40 bg-slate-200 rounded-md pulse-loader"></div>
            <div className="h-6 bg-slate-200 rounded w-3/4 pulse-loader"></div>
            <div className="h-4 bg-slate-200 rounded w-1/2 pulse-loader"></div>
          </div>
        ))}
      </div>
    );
  }

  if (trips.length === 0) {
    return (
      <div className="text-center py-20 border-2 border-dashed border-slate-300 rounded-lg">
        <Home className="mx-auto h-12 w-12 text-slate-400" />
        <h3 className="mt-4 text-xl font-semibold text-slate-700">No Trips Planned Yet</h3>
        <p className="mt-1 text-slate-500">Click "Plan New Trip" to start your next adventure!</p>
      </div>
    );
  }

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      {trips.map((trip) => (
        <TripCard key={trip.id} trip={trip} onEdit={onEdit} onDelete={onDelete} />
      ))}
    </div>
  );
}
Entities
Expense
{
  "name": "Expense",
  "type": "object",
  "properties": {
    "tripId": {
      "type": "string",
      "description": "The ID of the trip this expense belongs to"
    },
    "title": {
      "type": "string",
      "description": "What the expense was for"
    },
    "amount": {
      "type": "number",
      "description": "The amount of the expense"
    },
    "category": {
      "type": "string",
      "enum": [
        "food",
        "transport",
        "accommodation",
        "activities",
        "shopping",
        "other"
      ],
      "description": "The category of the expense"
    },
    "date": {
      "type": "string",
      "format": "date",
      "description": "The date the expense was made"
    }
  },
  "required": [
    "tripId",
    "title",
    "amount",
    "category",
    "date"
  ],
  "x-accessControl": {
    "permissions": {
      "read": "creator",
      "write": "creator"
    }
  }
}
Itinerary item
{
  "name": "ItineraryItem",
  "type": "object",
  "properties": {
    "tripId": {
      "type": "string",
      "description": "The ID of the trip this item belongs to"
    },
    "title": {
      "type": "string",
      "description": "The title of the itinerary item (e.g., 'Visit the Louvre')"
    },
    "date": {
      "type": "string",
      "format": "date",
      "description": "The date of the activity"
    },
    "startTime": {
      "type": "string",
      "description": "The start time of the activity (e.g., '10:00 AM')"
    },
    "endTime": {
      "type": "string",
      "description": "The end time of the activity (e.g., '1:00 PM')"
    },
    "category": {
      "type": "string",
      "enum": [
        "activity",
        "accommodation",
        "transportation",
        "food",
        "other"
      ],
      "description": "The category of the itinerary item"
    },
    "description": {
      "type": "string",
      "description": "A description of the item"
    },
    "location": {
      "type": "string",
      "description": "Address or location of the activity"
    },
    "bookingConfirmation": {
      "type": "string",
      "description": "Booking confirmation number or link"
    }
  },
  "required": [
    "tripId",
    "title",
    "date",
    "category"
  ],
  "x-accessControl": {
    "permissions": {
      "read": "creator",
      "write": "creator"
    }
  }
}
Packing ListItem
{
  "name": "PackingListItem",
  "type": "object",
  "properties": {
    "tripId": {
      "type": "string",
      "description": "The ID of the trip this item belongs to"
    },
    "itemName": {
      "type": "string",
      "description": "The name of the item to pack"
    },
    "category": {
      "type": "string",
      "enum": [
        "clothing",
        "toiletries",
        "documents",
        "electronics",
        "essentials",
        "other"
      ],
      "default": "other",
      "description": "The category of the packing item"
    },
    "packed": {
      "type": "boolean",
      "default": false,
      "description": "Whether the item has been packed"
    }
  },
  "required": [
    "tripId",
    "itemName"
  ],
  "x-accessControl": {
    "permissions": {
      "read": "creator",
      "write": "creator"
    }
  }
}
Trip
{
  "name": "Trip",
  "type": "object",
  "properties": {
    "destination": {
      "type": "string",
      "description": "The main destination of the trip"
    },
    "startDate": {
      "type": "string",
      "format": "date",
      "description": "The start date of the trip"
    },
    "endDate": {
      "type": "string",
      "format": "date",
      "description": "The end date of the trip"
    },
    "budget": {
      "type": "number",
      "description": "The total budget for the trip"
    },
    "coverImageUrl": {
      "type": "string",
      "description": "URL for a cover image of the destination"
    },
    "notes": {
      "type": "string",
      "description": "General notes about the trip"
    }
  },
  "required": [
    "destination",
    "startDate",
    "endDate"
  ],
  "x-accessControl": {
    "permissions": {
      "read": "creator",
      "write": "creator"
    }
  }
}

Styles: Global
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');

:root {
  --background: 220 14% 96%;
  --foreground: 222 47% 11%;
  --card: 0 0% 100%;
  --card-foreground: 222 47% 11%;
  --popover: 0 0% 100%;
  --popover-foreground: 222 47% 11%;
  --primary: 217 91% 60%;
  --primary-foreground: 210 40% 98%;
  --secondary: 210 40% 96.1%;
  --secondary-foreground: 222 47% 11%;
  --muted: 210 40% 96.1%;
  --muted-foreground: 215 20% 65%;
  --accent: 210 40% 96.1%;
  --accent-foreground: 222 47% 11%;
  --destructive: 0 84% 60%;
  --destructive-foreground: 210 40% 98%;
  --border: 214 32% 91%;
  --input: 214 32% 91%;
  --ring: 217 91% 60%;
  --radius: 0.75rem;
  --font-default: 'Inter', sans-serif;
}

body {
  font-family: var(--font-default);
  background-color: hsl(var(--background));
  color: hsl(var(--foreground));
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.pulse-loader {
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: .5;
  }
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s ease-out forwards;
  opacity: 0;
}

.animation-delay-300 {
  animation-delay: 0.3s;
}

.animation-delay-600 {
  animation-delay: 0.6s;
}

  
